# How we investigated the Hyper-V boot loop

[Português (Brasil)](INVESTIGATION.pt-BR.md) · [Setup guide](README.md)

**There is no definitive fix. The root cause is still unknown.** A separate Windows boot entry bypasses hardware Mode-Based Execution Control (MBEC) and lets Hyper-V and WSL 2 run on the tested Erying / Polestar HM570 with a Tiger Lake-H engineering sample (CPUID 0x806D0).

## What happened

Windows booted normally with Hyper-V off. With Hyper-V enabled in the standard boot configuration, the machine reset early, before sign-in. The next Windows boot recorded Kernel-Power event 41 with a bugcheck code of zero. There was no minidump to locate the reset.

## What we tested

| Hypothesis | Test | Result |
| --- | --- | --- |
| The reset depends on the hardware MBEC path | **A:** boot Hyper-V with hardware MBEC bypassed and XSAVE enabled. **B:** boot without the MBEC bypass. **A:** restore the bypass and boot again. | Both A boots ran Hyper-V and WSL 2 and executed AVX and AVX2 instructions. B reset before sign-in. The repeated result ties the failure to the hardware MBEC path in the tested Windows setup. |
| The way Hyper-V uses XSAVE and extended CPU state contributes to the failure | Turn XSAVE off globally and try the boot with hardware MBEC available. | Hyper-V started, at the cost of AVX and AVX2. Changing either path let the system boot, so the XSAVE result alone could not locate the fault. The published boot entry keeps XSAVE enabled. |
| Inconsistent AVX-512 reporting triggers the reset | With the BIOS AVX3 option off, one AVX-512 feature was advertised without its expected companions or corresponding CPU state. Enable AVX3, check the reported features, and retry with and without the MBEC bypass. | AVX-512 reporting became consistent, and an AVX-512F instruction probe passed with the bypass. Other BIOS settings also changed before that successful boot. In the later comparison with AVX3 still on, removing only the bypass brought back the reset. The AVX-512 inconsistency alone cannot explain the failure. |
| An ACPI interrupt-table error causes the reset | The MADT assigned local APIC non-maskable interrupt entries to the wrong processor IDs. A candidate used OpenCore to deliver a corrected table to Windows in memory. | Windows received the corrected table, and the Hyper-V reset persisted. The candidate correction was insufficient. The test used no BIOS flash. |
| Hardware MBEC fails on this CPU outside the direct Windows boot | Ordinary Linux/KVM guests ran. A targeted Linux test then exercised hardware MBEC and CPU state save and restore on all 16 logical processors. A separate Windows guest booted nested Hyper-V under KVM with MBEC support and OVMF firmware. | The targeted test passed. Nested Hyper-V ran with MBEC and Memory Integrity when tracing was off. A watchdog crash under heavy tracing disappeared on the repeat without tracing. KVM presents a filtered set of virtualization features and OVMF replaces the board firmware, so this setup did not reproduce the direct Windows boot. |

## What remains open

The CPU advertised hardware MBEC consistently, firmware contained matching microcode, and the Linux tests showed MBEC working in the configurations they exercised. The reset persisted after addressing the AVX-512 inconsistency and the MADT error in separate tests. The exact failing step is still unknown, as is the role of the engineering sample silicon, microcode, board firmware, or the way Hyper-V combines virtualization features on this platform.

The [setup guide](README.md) reproduces the working boot configuration. Its fallback entry turns off Virtual Secure Mode, which makes protections such as Memory Integrity and Credential Guard unavailable in that boot.
