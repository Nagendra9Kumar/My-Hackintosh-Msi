# AirPort_RTW88: no scan ever completes on AMD/Renoir — setupInterrupt() registers the legacy INTx vector, which this platform never delivers

**Suggested title:** `setupInterrupt() uses interrupt index 0 (legacy INTx); on AMD hosts the ISR is never entered, so scans never finish and TX ring fills`

**Submission note:** the repository ships source only as `AirPort_RTW88-Source.zip`, so there is no
source tree to open a line-level pull request against. This document is written to work either way —
as an issue with `airport-rtw88-msi-interrupt.patch` attached, or as the description of a PR that
replaces the zip once a source branch exists.

---

## Environment

| | |
|---|---|
| Machine | MSI Modern 14, AMD Ryzen 5 4500U (Renoir) |
| Wi-Fi | Realtek RTL8822CE, PCI `10ec:c822` |
| macOS | 13.7.8 Ventura |
| Bootloader | OpenCore 1.0.8 |
| Kext | AirPort_RTW88 2.0.1 (`com.rtw88.airport`), from the 1.0.1 release |

## Symptom

The kext loads and the radio is clearly alive, but no scan ever returns anything:

```
AirPort_RTW88: device started successfully
rtw88: scan start returnState=0 connected=0
[rtw88 ERR ?] failed to write TX skb to HCI        (x ~40, ~71 ms apart)
[rtw88 WARN ?] firmware failed to report density after scan
```

`system_profiler SPAirPortDataType` reports the MAC, `Firmware Version: RTL8822CE`, the full channel
list (1–14 and 36–165), `802.11 a/b/g/n/ac` and `AirDrop: Supported`. Wi-Fi switches on in the menu
bar. `airport -s` prints **"No networks found"**. `Country Code: ZZ`, `Locale: RoW`.

These read like three unrelated bugs, which is why they are worth reporting together — they are all
one bug.

## Root cause

`AirportRTW88::setupInterrupt()` (`src/kext/AirportRTW88.cpp:253`) passes interrupt index **0**:

```cpp
_intrSrc = IOInterruptEventSource::interruptEventSource(
    this,
    OSMemberFunctionCast(IOInterruptEventSource::Action,
                         this, &AirportRTW88::handleInterrupt),
    _pciDev, 0);
```

Index 0 is the legacy INTx pin. On this AMD/Renoir platform that vector is bound to `io-apic-1`,
the ACPI route does not deliver it, and the PCI command register keeps **Interrupt Disable (bit 10)**
asserted. Index 1 is the MSI vector bound to the device and does deliver.

`RTW88PCIDevice::setupInterrupt()` (`src/kext/RTW88PCIDevice.cpp:466`) has the identical defect, so
the `make` (IOEthernetController) target is affected too.

This is not a guess about the binary — the released 2.0.1 kext was disassembled:

```
$ otool -tvV AirPort_RTW88.kext/Contents/MacOS/AirPort_RTW88
...
00000000000648d6    xorl    %ecx, %ecx
00000000000648d8    callq   __ZN22IOInterruptEventSource20interruptEventSourceEP8OSObjectPFvS1_PS_iEP9IOServicei
```

`xorl %ecx,%ecx` loads the index argument, so the shipped binary really does request vector 0.

### Why this produces three different-looking failures

rtw88 is fully interrupt driven, so one dead vector removes both directions at once:

- **TX.** `BEDOK` completion never runs, so descriptors are never reclaimed. The BE ring fills,
  `rtw_pci_tx_write_data()` returns `-ENOSPC`, and `rtw_tx()` / `rtw_txq_push_skb()` log
  `failed to write TX skb to HCI` (`tx.c:592`, `tx.c:649`).
- **RX.** The firmware's scan-complete and adaptivity C2H reports are never read, so
  `wait_for_completion_timeout(&rtwdev->fw_scan_density, …)` times out at `main.c:1469` and logs
  `firmware failed to report density after scan`. No beacons are consumed, hence no scan results.

`_intrSrc->enable()` is already called in `start()`, so interrupt enablement was never the problem.
`compat_enable_msi()` is a no-op stub, but that does not matter: macOS binds the MSI source to the
device at `IOPCIDevice` start regardless.

## Platform evidence

Measured on this exact machine with a different driver for the same chip (so it describes the
platform, not this kext):

- `IOInterruptControllers = ("io-apic-1", "IOPCIMessagedInterruptController")` — two sources exist:
  vector 0 is the pin, vector 1 is MSI.
- `HIMR0 = 0x4FD` (enabled bits 0,2,3,4,5,6,7,10) vs `HISR0 = 0x100083` (pending bits 0,1,7,20).
  Bits 0 and 7 are both **pending and enabled**, i.e. the card *is* asserting the line — yet the
  ISR was entered 0 times. So it is neither a mask problem nor an RF problem.
- `Debug_PCI_CMD` = `0x406`: bit 10 (Interrupt Disable) is set. MSI ignores that bit; INTx does not.

## Fix

Probe both vectors, prefer the messaged one, and fall back to the pin when the provider exposes only
one source. `airport-rtw88-msi-interrupt.patch` implements this for both `AirportRTW88` and
`RTW88PCIDevice`, plus logging so a dead interrupt can be told apart from a dead radio:

```
AirPort_RTW88: interrupt vectors idx0=intx idx1=msi
AirPort_RTW88: interrupt source registered on vector 1
AirPort_RTW88: interrupt #1 on vector 1
```

The third line is the important one. Without it, "radio works but nothing completes" is
indistinguishable from "the interrupt never arrives" — which is exactly what made this take so long.

Applying the patch to the released source tree:

```bash
unzip AirPort_RTW88-Source.zip
cd AirPort_RTW88/Feixiao
git apply /path/to/airport-rtw88-msi-interrupt.patch
make airport          # NOT plain `make` — that builds the IOEthernetController variant
codesign --force --sign - --arch x86_64 build/out/AirPort_RTW88.kext/Contents/MacOS/AirPort_RTW88
```

## Result

With the patch, the same machine on the same macOS build goes from "Wi-Fi on, zero networks" to
scanning and associating normally.

## Testing

- [x] RTL8822CE `10ec:c822`, Ryzen 5 4500U, Ventura 13.7.8 — fixed, scans and associates.
- [ ] RTL8822BE on an Intel host — **needs a tester.** This is the case I could not exercise, and it
      is the one that matters for the fallback path: on a host where `getInterruptType(1, …)` fails,
      registration for vector 1 returns `NULL` and the loop falls back to vector 0, so behaviour
      should be unchanged. Worth confirming that the fallback actually engages rather than
      registering a dead source.

## Caveat / possible alternative

The unconditional "try vector 1 first" is deliberate: I could not rely on `getInterruptType(1, …)`
classifying the vector as `kIOInterruptTypePCIMessaged` on every platform, so the code tries the
messaged vector and relies on registration failing to detect absence. If you would rather gate it
strictly on the `kIOInterruptTypePCIMessaged` bit, that is a one-line change — but then hosts that
report vector 1 without the flag would stay broken.

A `pcim_enable_device`-style MSI enable in the driver would be a more faithful port of the Linux
path; I did not go that route because macOS already binds the MSI source before the driver starts,
so it is not required to fix this bug.

## Note on the version string

The 1.0.1 release ships a kext whose `CFBundleVersion` is `2.0.1`, but `AirPort_RTW88-Source.zip` in
the same tag is version `2.0.0` and its `CHANGELOG.md` tops out at `2.0.0`. The two trees are
otherwise byte-identical apart from that string, so the published binary appears to have been built
from this source with a version bump and different compiler flags (the release binary is ~62 KB
larger). Worth reconciling so that a source build reports the same version as the release.
