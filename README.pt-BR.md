# Loop de reinicialização do Hyper-V / WSL 2 na Erying Polestar HM570 Corrigido (Intel Core i7 11th Gen ES (Erying), CPU 0000 / CPUID 0x806D0)

[English](README.md) · [Investigação](INVESTIGATION.pt-BR.md)

**Ainda não existe uma solução definitiva. A causa raiz continua desconhecida.** O procedimento abaixo usa uma entrada de inicialização separada do Windows para fazer o Hyper-V e o WSL 2 funcionarem na placa testada.

Na Erying / Polestar HM570 com o processador Intel Core i7 11th Gen ES (Erying) (`Genuine Intel(R) CPU 0000 @ 2.60GHz`, CPUID `0x806D0`), habilitar o Hyper-V ou a Plataforma de Máquina Virtual pode provocar um loop já na primeira reinicialização do Windows. No sistema testado, a máquina reiniciava durante a inicialização do Hyper-V, antes da tela de login, sem tela azul observada, bugcheck registrado ou minidump. O Windows registrou o evento Kernel-Power 41. O ponto exato da falha ainda é desconhecido. Uma entrada separada que contorna o Mode-Based Execution Control (MBEC) por hardware permitiu iniciar o Hyper-V e o WSL 2 com XSAVE, AVX e AVX2 disponíveis.

## Resumo rápido

- Mantenha VT-x e VT-d habilitados e comece em uma sessão do Windows que inicie normalmente.
- Faça um backup do BCD e tenha a chave de recuperação do BitLocker à mão antes de alterar a configuração.
- Crie uma segunda entrada de inicialização com Hyper-V ligado, MBEC por hardware contornado e VSM desligado.
- Teste a entrada alternativa em uma única inicialização. Verifique o Hyper-V ou o WSL 2 antes de torná-la a entrada padrão.

### Método manual com BCDEdit

Leia [Antes de começar](#antes-de-começar) primeiro. Execute os comandos um por vez em um PowerShell de 64 bits como administrador. Pare se algum deles falhar. Exporte para um novo arquivo de backup e substitua `{FALLBACK-GUID}`, incluindo as chaves, pelo identificador completo retornado por `/copy`.

```powershell
bcdedit /export 'C:\bcd-before-hyperv-fallback.bcd'
bcdedit /copy '{current}' /d 'Windows - Hyper-V MBEC fallback'
bcdedit /set '{FALLBACK-GUID}' hypervisorlaunchtype auto
bcdedit /set '{FALLBACK-GUID}' hypervisorloadoptions DISABLEHARDWAREMBEC
bcdedit /set '{FALLBACK-GUID}' vsmlaunchtype off
bcdedit /enum '{FALLBACK-GUID}'
bcdedit /bootsequence '{FALLBACK-GUID}'
```

Antes de executar o último comando, confira as três configurações e a ausência de `xsavedisable`. Se a entrada de origem tiver configurações de inicialização personalizadas, use os scripts recomendados abaixo para verificar se ela pode transmitir opções inseguras. Reinicie normalmente depois de agendar com sucesso. Nas inicializações seguintes, o Gerenciador de Inicialização do Windows volta a usar a entrada padrão. Para desfazer pelo método manual, inicie pela entrada original e execute `bcdedit /delete '{FALLBACK-GUID}'` ou restaure o BCD exportado.

### Método recomendado com scripts

Use os [scripts de configuração, auditoria e teste de uma única inicialização](#configurar-e-testar-uma-vez). Eles conferem o carregador atual, exportam o BCD antes da configuração e registram os identificadores das duas entradas para facilitar a reversão.

O procedimento altera os Dados de Configuração da Inicialização do Windows (BCD) e usa a BIOS e as tabelas ACPI existentes. Mantenha a virtualização Intel (VT-x/VMX) e VT-d habilitados, como na configuração testada. A opção AVX3 da BIOS é opcional para AVX-512, e a disponibilidade no menu depende do firmware. Habilitar AVX3 permitiu usar AVX-512F na entrada alternativa. A inicialização com MBEC por hardware continuou falhando com AVX3 habilitado. O procedimento dispensa a gravação de firmware e a substituição de tabelas ACPI.

## Antes de começar

- Use uma instalação x64 do Windows com suporte ao Hyper-V e habilite os componentes necessários ao seu uso, como a Plataforma de Máquina Virtual para WSL 2. Os scripts configuram as entradas de inicialização. Se o carregador da instalação que funciona estiver configurado para iniciar o Hyper-V, execute `bcdedit /set '{current}' hypervisorlaunchtype off` depois de tomar os cuidados com o BitLocker descritos abaixo e antes da primeira reinicialização com esses componentes habilitados.
- Use um PowerShell de 64 bits como administrador. Mantenha uma cópia da chave de recuperação do BitLocker acessível em outro dispositivo ou em papel. Se o BitLocker proteger o volume do sistema, suspenda a proteção durante as alterações no BCD e os testes de inicialização. Confirme que ela continua suspensa antes de novas alterações no BCD e reative-a ao concluir os testes.
- Alterar o BCD pode impedir o Windows de iniciar ou acionar a recuperação do BitLocker. Tenha uma mídia de recuperação do Windows e um backup utilizável antes de prosseguir. A entrada normal serve como alternativa se o Gerenciador de Inicialização do Windows continuar acessível. [Orientações da Microsoft sobre o BCDEdit](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/editing-boot-options)

### Segurança e desempenho

- `DISABLEHARDWAREMBEC` contorna o MBEC por hardware. Quando o HVCI funciona por emulação de software (Restricted User Mode), o custo de desempenho pode ser maior do que com MBEC por hardware. [Orientações da Microsoft sobre Integridade da Memória](https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity)
- `vsmlaunchtype Off` desliga o Modo Seguro Virtual (VSM) nessa entrada. Assim, as proteções da segurança baseada em virtualização (VBS), como HVCI (Integridade da Memória) e Credential Guard, ficam indisponíveis nessa inicialização. [Referência da Microsoft para o BCDEdit](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/bcdedit--set#virtual-secure-mode)
- A entrada alternativa testada executa o Hyper-V e o WSL 2 com VSM desligado. O desempenho do HVCI por software nessa máquina continua sem medição.

## Configurar e testar uma vez

1. Inicie em uma sessão funcional do Windows. Na pasta do repositório, simule, aplique e audite a configuração, nessa ordem. Pare se um comando der erro ou se a auditoria falhar.

   ```powershell
   .\tools\windows\bcd\setup-bcd-dual-mode.ps1
   .\tools\windows\bcd\setup-bcd-dual-mode.ps1 -Apply
   .\tools\windows\bcd\audit-bcd-dual-mode.ps1
   ```

   O script de configuração exporta todo o BCD para `%SystemDrive%\BcdBackups\TigerLakeHyperV` antes de alterá-lo e registra os identificadores das duas entradas em `%ProgramData%\TigerLakeHyperV\bcd-dual-mode.json`. Guarde o backup original em um local acessível pelo ambiente de recuperação. Uma falha na configuração pode deixar alterações no carregador original ou no Gerenciador de Inicialização. Se o script falhar após começar a aplicar as alterações, confira o erro e restaure o backup indicado antes de reiniciar.

   | Configuração do BCD | Windows - Normal (padrão) | Windows - Hyper-V MBEC fallback |
   | --- | --- | --- |
   | `hypervisorlaunchtype` | `Off` | `Auto` |
   | `hypervisorloadoptions` | Sem valor | `DISABLEHARDWAREMBEC` |
   | `xsavedisable` | Sem valor | Sem valor |
   | `vsmlaunchtype` | Sem valor | `Off` |

   As duas entradas usam a instalação existente do Windows. O script também torna o menu do Gerenciador de Inicialização visível e configura a espera padrão em oito segundos.

2. Agende a entrada alternativa somente para a próxima inicialização. Quando o comando de agendamento terminar com sucesso, reinicie o Windows normalmente. A reinicialização é manual com os comandos mostrados aqui.

   ```powershell
   .\tools\windows\bcd\schedule-hyperv-diagnostic-once.ps1 -Apply
   ```

   A entrada normal permanece como padrão. Se necessário, selecione **Windows - Hyper-V MBEC fallback** no menu de inicialização. Se a máquina reiniciar durante o teste e o menu estiver acessível, selecione **Windows - Normal (AVX, Hyper-V off)**.

## Verificar a inicialização pela entrada alternativa

Depois que o Windows chegar à área de trabalho, execute os comandos em um PowerShell como administrador.

```powershell
bcdedit /enum '{current}'
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent
```

A entrada atual deve mostrar `hypervisorlaunchtype Auto`, `hypervisorloadoptions DISABLEHARDWAREMBEC` e `vsmlaunchtype Off`, com `xsavedisable` ausente. `HypervisorPresent` deve retornar `True`. Inicie uma máquina virtual no Hyper-V. Se já tiver uma distribuição WSL 2, você também pode executar os comandos abaixo e conferir se a distribuição escolhida usa a versão 2 e inicia. Substitua `Ubuntu` pelo nome da sua distribuição.

```powershell
wsl --list --verbose
wsl --distribution Ubuntu -- uname -srvm
```

É possível usar um teste opcional em Python 3 x64 para executar instruções AVX representativas em processos separados.

```powershell
python .\tools\collect\windows\probe_avx_execution.py --json
```

Confira se `avx` e `avx2` retornam `PASS`. O teste retorna código de saída 1 se houver falha em qualquer conjunto de instruções, inclusive `avx512f`, que é opcional. Depois de reiniciar pela entrada normal padrão, `HypervisorPresent` deve retornar `False`.

## Iniciar o Hyper-V por padrão

Depois de testar a entrada alternativa em uma única inicialização, siga os mesmos cuidados com o BitLocker e execute os comandos um por vez em um PowerShell como administrador. Pare se algum comando falhar.

```powershell
$state = Get-Content -Raw "$env:ProgramData\TigerLakeHyperV\bcd-dual-mode.json" | ConvertFrom-Json
bcdedit /default $state.DiagnosticIdentifier
.\tools\windows\bcd\audit-bcd-dual-mode.ps1 -ExpectHyperVDefault
```

Se você usou o método manual, execute `bcdedit /default '{FALLBACK-GUID}'` com o identificador retornado por `/copy` e verifique o resultado com `bcdedit /enum '{bootmgr}' /v`. Antes da alteração, use a mesma listagem para anotar o identificador da entrada padrão anterior.

O Hyper-V e o WSL 2 estarão disponíveis nas reinicializações normais, com VBS desligado em todos os boots pela entrada alternativa. Mantenha o menu de inicialização visível para selecionar a entrada original caso alguma inicialização falhe. Para restaurar a entrada normal como padrão, execute `bcdedit /default $state.NormalIdentifier` e repita a auditoria sem `-ExpectHyperVDefault`. No método manual, use o identificador da entrada padrão anterior.

## Desfazer a alteração

Inicie por **Windows - Normal (AVX, Hyper-V off)** e abra um PowerShell como administrador. Siga os mesmos cuidados com o BitLocker antes de editar o BCD.

```powershell
.\tools\windows\bcd\remove-bcd-dual-mode.ps1
.\tools\windows\bcd\remove-bcd-dual-mode.ps1 -Apply
```

O script de remoção exclui a entrada alternativa que ele gerencia, preserva a entrada normal com o Hyper-V desligado e arquiva o arquivo de estado. A descrição alterada da entrada normal e as configurações do menu de inicialização continuam em vigor.

Para restaurar exatamente o BCD anterior à configuração, importe o backup original indicado pelo script em um PowerShell como administrador na mesma máquina. Substitua o caminho abaixo pelo arquivo real. A importação substitui todo o BCD do sistema, incluindo alterações feitas depois do backup. As configurações originais podem trazer de volta a falha de inicialização se o Hyper-V já estava habilitado.

```powershell
bcdedit /import 'X:\path\to\original-backup.bcd'
```

Após importar com sucesso, confirme as entradas esperadas com `bcdedit /enum all`. Se o arquivo de estado gerenciado ainda existir, arquive-o antes de executar o script de configuração novamente. Caso o Windows não inicie, use o Ambiente de Recuperação do Windows e identifique a instalação e o BCD corretos antes de restaurar o backup. As letras das unidades podem mudar no ambiente de recuperação. [Referência de comandos do BCD da Microsoft](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/bcdedit-command-line-options?view=windows-11)

## Evidências e limitações

Na máquina testada, a configuração alternativa funcionou antes e depois de um boot de controle que reiniciou com MBEC por hardware habilitado. Hyper-V, AVX, AVX2 e WSL 2 funcionaram nos dois boots bem-sucedidos. Um teste posterior com AVX3 habilitado na BIOS também reiniciou quando usou MBEC por hardware. A causa raiz continua desconhecida. O papel do silício, do microcódigo, do firmware ou do Hyper-V segue em investigação. O procedimento reproduz a configuração que funcionou e usa o firmware existente.

## Hardware testado

| Placa | BIOS | Processador | Compilação do Windows | Resultado |
| --- | --- | --- | --- | --- |
| Erying / Polestar HM570 | AMI `THM570111` | Intel Core i7 11th Gen ES (Erying), `Genuine Intel(R) CPU 0000 @ 2.60GHz`, CPUID `0x806D0` | `26200`, registrada no sistema de teste | Com MBEC por hardware habilitado, o sistema reiniciou durante o boot. Pela entrada alternativa, Hyper-V, WSL 2, AVX e AVX2 funcionaram. |

Relate testes bem-sucedidos ou com falha no [formulário de compatibilidade de hardware](.github/ISSUE_TEMPLATE/hardware-report.yml). Inclua o modelo da placa, a versão da BIOS, o CPUID, a compilação do Windows e o que aconteceu. Omita números de série e chaves de recuperação do BitLocker.
