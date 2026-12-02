# Hyper-V boot loop / WSL2 restart loop on Erying Polestar HM570 (Intel Core i7 11th Gen ES (Erying), CPU 0000 / CPUID 0x806D0)

If your Erying / Polestar HM570 with an Intel Core i7 11th Gen ES (Erying) processor (`Genuine Intel(R) CPU 0000 @ 2.60GHz`, CPUID `0x806D0`) reboots when enabling Hyper-V / Virtual Machine Platform, a Hyper-V boot loop or WSL2 restart loop can show up on the first Windows restart. On the tested system, Windows reset early during Hyper-V startup, before sign-in, with no reported blue screen, recorded bugcheck or minidump. Windows recorded Kernel-Power event 41. The exact reset point was not captured. A separate boot entry that bypasses hardware Mode-Based Execution Control (MBEC) let Hyper-V and WSL 2 start while keeping XSAVE, AVX and AVX2 available.

## TL;DR

- Keep VT-x and VT-d enabled and start from a working Windows boot.
- Back up the BCD and keep your BitLocker recovery key handy before making changes.
- Create a second boot entry with Hyper-V on, hardware MBEC bypassed and VSM off.
- Test the fallback for one boot. Check Hyper-V or WSL 2 before making it the default.

### Manual method with BCDEdit

Read [Before you start](#before-you-start) first. Run these commands one at a time in an elevated 64-bit PowerShell session. Stop on any error. Export to a new backup file and replace `{FALLBACK-GUID}` (including the braces) with the complete identifier returned by `/copy`.

```powershell
bcdedit /export 'C:\bcd-before-hyperv-fallback.bcd'
bcdedit /copy '{current}' /d 'Windows - Hyper-V MBEC fallback'
bcdedit /set '{FALLBACK-GUID}' hypervisorlaunchtype auto
bcdedit /set '{FALLBACK-GUID}' hypervisorloadoptions DISABLEHARDWAREMBEC
bcdedit /set '{FALLBACK-GUID}' vsmlaunchtype off
bcdedit /enum '{FALLBACK-GUID}'
bcdedit /bootsequence '{FALLBACK-GUID}'
```

Confirm the three settings and that `xsavedisable` is absent before scheduling. If the source entry has custom boot overrides, use the recommended scripts below to check for unsafe inherited settings. Restart normally after scheduling succeeds. Boot Manager returns to its existing default on subsequent starts. For manual rollback, boot the original entry and run `bcdedit /delete '{FALLBACK-GUID}'`, or restore the exported BCD.

### Recommended method with scripts

Use the [setup, audit and one-time boot scripts](#set-up-and-boot-once). They check the current loader, export the BCD before setup and record both entry IDs for rollback.

The workaround changes Windows Boot Configuration Data (BCD). It uses the existing BIOS and ACPI tables. Keep Intel virtualization (VT-x/VMX) and VT-d enabled, as on the tested setup. BIOS AVX3 is optional for AVX-512 and menu availability depends on the firmware. Enabling AVX3 exposed working AVX-512F with the fallback, and the hardware-MBEC boot still failed with AVX3 enabled. The procedure requires no firmware flash or ACPI override.

## Before you start

- Use an x64 Windows installation with Hyper-V support and enable the Windows components required for your use case, such as Virtual Machine Platform for WSL 2. The scripts configure boot entries. If the working loader is set to launch Hyper-V, set `bcdedit /set '{current}' hypervisorlaunchtype off` after the BitLocker precautions below and before the first restart with those components enabled.
- Use an elevated 64-bit PowerShell session. Keep a copy of the BitLocker recovery key accessible from another device or on paper. If BitLocker protects the OS volume, suspend protection for the planned BCD changes and test boots. Check that it is suspended before additional BCD writes and resume it when you finish testing.
- BCD changes can prevent Windows from booting or trigger BitLocker recovery. Have Windows recovery media and a usable backup before proceeding. The normal boot entry offers a fallback if Windows Boot Manager remains accessible. [Microsoft's BCDEdit guidance](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/editing-boot-options)

### Security and performance

- `DISABLEHARDWAREMBEC` bypasses hardware MBEC. When HVCI runs with software emulation (Restricted User Mode), it can cost more performance than hardware MBEC. [Microsoft's Memory Integrity guidance](https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity)
- `vsmlaunchtype Off` disables Virtual Secure Mode for that entry, so VBS protections such as HVCI (Memory Integrity) and Credential Guard are unavailable in that boot. [Microsoft's BCDEdit reference](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/bcdedit--set#virtual-secure-mode)
- The tested fallback runs Hyper-V and WSL 2 with VSM off. Software HVCI performance was not measured on this machine.

## Set up and boot once

1. Start from a working Windows boot. From the repository folder, preview, apply and audit the settings in order. Stop if a command errors or the audit fails.

   ```powershell
   .\tools\windows\bcd\setup-bcd-dual-mode.ps1
   .\tools\windows\bcd\setup-bcd-dual-mode.ps1 -Apply
   .\tools\windows\bcd\audit-bcd-dual-mode.ps1
   ```

   Setup exports the full BCD store under `%SystemDrive%\BcdBackups\TigerLakeHyperV` before editing it and records both entry IDs in `%ProgramData%\TigerLakeHyperV\bcd-dual-mode.json`. Save the original backup somewhere accessible from recovery. A failed setup can leave changes to the original loader or Boot Manager. If it reports failure after starting the changes, inspect the error and recover from the printed backup before restarting.

   | BCD setting | Windows - Normal (default) | Windows - Hyper-V MBEC fallback |
   | --- | --- | --- |
   | `hypervisorlaunchtype` | `Off` | `Auto` |
   | `hypervisorloadoptions` | Unset | `DISABLEHARDWAREMBEC` |
   | `xsavedisable` | Unset | Unset |
   | `vsmlaunchtype` | Unset | `Off` |

   Both entries use your existing Windows installation. Setup also makes the Windows Boot Manager menu visible and sets its timeout to eight seconds by default.

2. Schedule the fallback for the next boot only. After the scheduling command succeeds, restart Windows normally. The scripts do not restart Windows with the commands shown here.

   ```powershell
   .\tools\windows\bcd\schedule-hyperv-diagnostic-once.ps1 -Apply
   ```

   The normal entry remains the default. You can select **Windows - Hyper-V MBEC fallback** in the boot menu when needed. If the test boot resets, choose **Windows - Normal (AVX, Hyper-V off)** if Boot Manager is accessible.

## Verify the fallback boot

Run the following from an elevated PowerShell session after Windows reaches the desktop.

```powershell
bcdedit /enum '{current}'
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent
```

The current entry should have `hypervisorlaunchtype Auto`, `hypervisorloadoptions DISABLEHARDWAREMBEC`, `vsmlaunchtype Off`, and no `xsavedisable` entry. `HypervisorPresent` should return `True`. Start a Hyper-V VM or, if you already have a WSL 2 distribution, run the following and confirm the chosen distribution uses version 2 and starts. Replace `Ubuntu` with your distribution's name.

```powershell
wsl --list --verbose
wsl --distribution Ubuntu -- uname -srvm
```

An optional x64 Python 3 probe executes representative AVX instructions in separate child processes.

```powershell
python .\tools\collect\windows\probe_avx_execution.py --json
```

Check that `avx` and `avx2` report `PASS`. The probe returns exit code 1 if any instruction set fails, including optional `avx512f`. A subsequent restart using the normal default should return `False` for `HypervisorPresent`.

## Start Hyper-V by default

After verifying the fallback in a one-time boot, follow the same BitLocker precautions and run these commands one at a time in elevated PowerShell. Stop on any error.

```powershell
$state = Get-Content -Raw "$env:ProgramData\TigerLakeHyperV\bcd-dual-mode.json" | ConvertFrom-Json
bcdedit /default $state.DiagnosticIdentifier
.\tools\windows\bcd\audit-bcd-dual-mode.ps1 -ExpectHyperVDefault
```

If you used the manual method, use `bcdedit /default '{FALLBACK-GUID}'` with the GUID returned by `/copy` and confirm it with `bcdedit /enum '{bootmgr}' /v`. Record the previous default's GUID from that same listing before making the change.

Hyper-V and WSL 2 will be available on ordinary restarts, with the fallback's VBS trade-off on every boot. Keep the boot menu visible so you can select the original entry if a later boot fails. To restore the normal default, run `bcdedit /default $state.NormalIdentifier` and audit again without `-ExpectHyperVDefault`. With the manual method, use the previous default's GUID.

## Undo the change

Boot into **Windows - Normal (AVX, Hyper-V off)** and open an elevated PowerShell session. Follow the same BitLocker precautions before editing BCD.

```powershell
.\tools\windows\bcd\remove-bcd-dual-mode.ps1
.\tools\windows\bcd\remove-bcd-dual-mode.ps1 -Apply
```

Removal deletes the managed fallback, preserves the normal entry with Hyper-V off and archives the state file. It leaves the normal entry's changed description and boot-menu settings in place.

To restore the exact pre-setup BCD, import the original backup printed by setup from an elevated session on the same machine. Replace the path below with the actual file. Import replaces the system BCD store, including changes made after the backup. Its original settings may reintroduce the boot failure if Hyper-V was already enabled.

```powershell
bcdedit /import 'X:\path\to\original-backup.bcd'
```

After a successful import, confirm the expected entries with `bcdedit /enum all`. If the managed state file remains, archive it before rerunning setup. If Windows cannot boot, use Windows Recovery Environment and identify the correct installation and boot store before restoring the backup. Drive letters can differ in recovery. [Microsoft's BCD command reference](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/bcdedit-command-line-options?view=windows-11)

## Evidence and limitations

On the tested system, boots with the workaround succeeded before and after a control boot with hardware MBEC enabled that reset. Both successful boots verified Hyper-V, AVX, AVX2 and WSL 2. A later retry with BIOS AVX3 enabled also reset when hardware MBEC was used. The root cause remains unknown. The findings do not distinguish a silicon, microcode, firmware or Hyper-V interaction. The procedure reproduces the tested boot configuration and does not repair firmware.

## Tested hardware

| Board | BIOS | CPU | Windows build | Result |
| --- | --- | --- | --- | --- |
| Erying / Polestar HM570 | AMI `THM570111` | Intel Core i7 11th Gen ES (Erying), `Genuine Intel(R) CPU 0000 @ 2.60GHz`, CPUID `0x806D0` | `26200` recorded on the test system | Hardware MBEC enabled reset during boot. With the fallback, Hyper-V, WSL 2, AVX and AVX2 passed. |

Report a successful or failed test with the [Works on my machine / Doesn't work issue form](.github/ISSUE_TEMPLATE/hardware-report.yml). Include the board model, BIOS version, CPUID, Windows build and what happened. Leave out serial numbers and BitLocker recovery keys.

## Resumo em português

Na Erying / Polestar HM570 testada com o Intel Core i7 11th Gen ES (Erying) (`CPU 0000`, CPUID `0x806D0`), o Windows reiniciava durante o boot do Hyper-V com MBEC por hardware. Com VT-x/VT-d já habilitados, abra o PowerShell como administrador, guarde a chave do BitLocker e suspenda a proteção se aplicável. Execute o setup primeiro em simulação, depois com `-Apply`, e audite a configuração. Agende um único boot pelo fallback, que usa `DISABLEHARDWAREMBEC`, mantém XSAVE e desliga VSM. Confira `HypervisorPresent = True` e inicie uma VM ou uma distribuição WSL 2.

A entrada normal fica como padrão após o setup, com Hyper-V desligado. Se o teste funcionar, você pode tornar o fallback [a entrada padrão](#start-hyper-v-by-default) e iniciar Hyper-V e WSL 2 em todos os boots, com VBS desativado nessa entrada. Para desfazer, inicie pela entrada normal e use o script de remoção. O backup inicial permite restaurar o BCD completo. Alterar o BCD pode impedir o boot ou acionar a recuperação do BitLocker. A causa raiz ainda está em aberto. O procedimento dispensa flash de BIOS e alteração de ACPI.
