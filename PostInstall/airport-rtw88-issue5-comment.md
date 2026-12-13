# Comment for issue #5 (recommended submission)

> Post as a comment on https://github.com/xnoah222/Realtek-AirPort-Family/issues/5
> Rather than a new issue — #5 is the same defect, and this closes its open caveat.
> A standalone issue would fragment the evidence.

---

Independent confirmation on **RTL8822CE / AMD Ryzen (Renoir) / Ventura 13.7.8**, which also resolves
the caveat at the end of the report above:

> *"I could not confirm from logs which interrupt index was chosen on the final clean build … so MSI
> as the cause is the most likely explanation, not a verified one."*

On this platform it is verified, and the mechanism is slightly different from the Intel case
described above — worth recording because it explains why the legacy pin is not merely "not
preferred" but genuinely dead.

## Environment

| | |
|---|---|
| Machine | MSI Modern 14, AMD Ryzen 5 4500U (Renoir) |
| Wi-Fi | RTL8822CE, PCI `10ec:c822` |
| macOS | 13.7.8 Ventura |
| Bootloader | OpenCore 1.0.8 |
| Kext | AirPort_RTW88 2.0.1 from the 1.0.1 release |

Same symptom set, same log signature:

```
AirPort_RTW88: device started successfully
rtw88: scan start returnState=0 connected=0
[rtw88 ERR ?] failed to write TX skb to HCI        (x ~40, ~71 ms apart)
[rtw88 WARN ?] firmware failed to report density after scan
```

Interface up, MAC and firmware version reported, full channel list, `airport -s` → "No networks
found". No `dma alloc failed` lines either, so the bounce-buffer path is not implicated here either.

## Why the legacy pin is dead on AMD

On this host `ioreg` shows **two** interrupt controllers for the device:

```
IOInterruptControllers = ("io-apic-1", "IOPCIMessagedInterruptController")
```

So index 0 is the INTx pin and index 1 is a real, distinct MSI vector — not the same source under a
second index. And the pin fails for two independent reasons:

- `HIMR0 = 0x4FD` (enabled bits 0,2,3,4,5,6,7,10) vs `HISR0 = 0x100083` (pending bits 0,1,7,20).
  Bits 0 and 7 are both **pending and enabled** — the card *is* asserting the line — yet the ISR was
  entered 0 times. Neither a mask problem nor an RF problem.
- `PCI_CMD = 0x406`: **bit 10 (Interrupt Disable) is set**. MSI ignores that bit; INTx does not.

That measurement came from a different driver for the same chip on the same machine, so it describes
the platform rather than this kext.

## The released 2.0.1 binary still has the bug

Worth stating explicitly, because the patch here is a source build and the release artifact is
unfixed:

```
$ otool -tvV AirPort_RTW88.kext/Contents/MacOS/AirPort_RTW88
...
00000000000648d6    xorl    %ecx, %ecx
00000000000648d8    callq   __ZN22IOInterruptEventSource20interruptEventSourceEP8OSObjectPFvS1_PS_iEP9IOServicei
```

`xorl %ecx,%ecx` loads the index argument, so shipping 2.0.1 still requests vector 0. Users on AMD
will keep hitting this until a release includes the fix.

## One more site, not covered by the attached patch

`RTW88PCIDevice::setupInterrupt()` (`src/kext/RTW88PCIDevice.cpp:466`) hardcodes index 0 in exactly
the same way. It is the `make` (IOEthernetController) target rather than `make airport`, so it does
not affect the AirPort kext — but it carries the same defect and is worth fixing at the same time.

## What I changed

Probe both vectors, prefer the messaged one, fall back to the pin when registration for index 1
returns `NULL` (which is how a host with a single source is detected, without needing to classify the
platform):

```cpp
int type0 = 0, type1 = 0;
IOReturn r0 = _pciDev ? _pciDev->getInterruptType(0, &type0) : kIOReturnError;
IOReturn r1 = _pciDev ? _pciDev->getInterruptType(1, &type1) : kIOReturnError;

int order[2] = { 1, 0 };          /* messaged first, pin as fallback */
int orderCount = 2;

for (int i = 0; i < orderCount && !_intrSrc; i++) {
    _intrSrc = IOInterruptEventSource::interruptEventSource(
        this, OSMemberFunctionCast(IOInterruptEventSource::Action,
                                   this, &AirportRTW88::handleInterrupt),
        _pciDev, order[i]);
    if (_intrSrc) _intrIndex = order[i];
}
```

Plus the logging that was missing, which is the reason this took so long to pin down — without it,
"radio works but nothing completes" and "the interrupt never arrives" are indistinguishable:

```
AirPort_RTW88: interrupt vectors idx0=intx idx1=msi
AirPort_RTW88: interrupt source registered on vector 1
AirPort_RTW88: interrupt #1 on vector 1        <- ISR actually entered
```

Result on the hardware above: scanning and association work, and the TX skb errors are gone.

I deliberately did **not** gate on the `kIOInterruptTypePCIMessaged` bit the way the attached patch
does. On this host the bit is not something I could rely on being set consistently, so the code tries
index 1 and lets registration failure detect absence. If you prefer strict gating on the bit, it is a
one-line change — but then any host that exposes vector 1 without setting the flag stays broken.

A `pcim_enable_device`-style MSI enable would be a more faithful port of the Linux path; I left it
out because macOS binds the MSI source before the driver starts, so it is not required to fix this.

## Reproduction / testing

- [x] RTL8822CE `10ec:c822`, Ryzen 5 4500U, Ventura 13.7.8 — fixed, scans and associates.
- [x] RTL8822BE on Tahoe 26.7 — fixed by the patch in the original report.
- [ ] RTL8822BE on an **Intel** host with the fallback path taken — still untested. The fallback is
      the whole safety mechanism for non-AMD machines, so it would be good to know that index 1
      returns `NULL` there rather than registering a dead source.

## Related

The version mismatch noted in the caveat is tracked separately in #7 — I reproduced it: the 1.0.1
tag's `AirPort_RTW88-Source.zip` reports `CFBundleVersion 2.0.0` with `CHANGELOG.md` topping out at
2.0.0, while the release binary reports 2.0.1. The two trees are byte-identical apart from that
string, so the published binary appears to have been built from this source with a version bump and
different compiler flags (it is ~62 KB larger). Reconciling this would make source builds report the
same version as releases, which matters when triaging reports like this one.

Patch attached: `airport-rtw88-msi-interrupt.patch`. Verified to apply cleanly to the 1.0.1 tag
source with `git apply` from `AirPort_RTW88/Feixiao`, and to reproduce the source of the build that
runs on this laptop.
