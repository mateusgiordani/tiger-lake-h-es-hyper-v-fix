# Como investigamos o loop de reinicialização do Hyper-V

[English](INVESTIGATION.md) · [Guia de configuração](README.pt-BR.md)

**Ainda não existe uma solução definitiva. A causa raiz continua desconhecida.** Uma entrada de inicialização separada do Windows contorna o Mode-Based Execution Control (MBEC) por hardware e permite usar Hyper-V e WSL 2 na Erying / Polestar HM570 testada com uma amostra de engenharia Tiger Lake-H (CPUID 0x806D0).

## O que aconteceu

O Windows iniciava normalmente com Hyper-V desligado. Ao habilitar o Hyper-V na configuração padrão de inicialização, a máquina reiniciava antes da tela de login. Na inicialização seguinte, o Windows registrava o evento Kernel-Power 41 com código de bugcheck zero. Não havia minidump para localizar o ponto da falha.

## O que testamos

| Hipótese | Teste | Resultado |
| --- | --- | --- |
| O reset depende do uso de MBEC por hardware | **A:** iniciar o Hyper-V com o MBEC por hardware contornado e o XSAVE ativo. **B:** iniciar sem contornar o MBEC. **A:** restaurar o contorno e iniciar novamente. | Nos dois boots A, Hyper-V e WSL 2 funcionaram e as instruções AVX e AVX2 rodaram. No boot B, a máquina reiniciou antes do login. A repetição liga a falha ao caminho de MBEC por hardware na configuração Windows testada. |
| O modo como o Hyper-V usa o XSAVE e o estado estendido da CPU contribui para a falha | Desligar o XSAVE globalmente e testar o boot com MBEC por hardware disponível. | O Hyper-V iniciou, com perda de AVX e AVX2. Alterar qualquer um dos dois caminhos permitiu iniciar, então o resultado do XSAVE por si só não localizou a falha. A entrada publicada mantém o XSAVE ativo. |
| A identificação inconsistente do AVX-512 provoca o reset | Com a opção AVX3 desligada na BIOS, um recurso AVX-512 era anunciado sem os recursos esperados e sem o estado correspondente da CPU. Habilitar AVX3, conferir os recursos anunciados e testar com e sem o contorno de MBEC. | A identificação do AVX-512 ficou coerente e um teste de instruções AVX-512F passou com o contorno. Outras opções da BIOS também mudaram antes desse boot bem-sucedido. Na comparação posterior, ainda com AVX3 ligado, bastou retirar o contorno do MBEC para o reset voltar. A inconsistência do AVX-512 sozinha não explica a falha. |
| Um erro na tabela de interrupções ACPI causa o reset | A MADT associava interrupções não mascaráveis do APIC local a IDs incorretos de processador. A candidata usou o OpenCore para entregar ao Windows uma tabela corrigida em memória. | O Windows recebeu a tabela corrigida e o reset do Hyper-V persistiu. A correção candidata foi insuficiente. O teste dispensou a gravação da BIOS. |
| O MBEC por hardware falha nessa CPU fora do boot direto do Windows | Máquinas virtuais comuns rodaram em Linux/KVM. Em seguida, um teste no Linux exercitou o MBEC por hardware e o salvamento e a restauração do estado da CPU nos 16 processadores lógicos. Em outra etapa, um convidado Windows iniciou o Hyper-V aninhado sobre KVM com suporte a MBEC e firmware OVMF. | O teste direto no Linux passou. Com o rastreamento desligado, o Hyper-V aninhado funcionou com MBEC e Integridade da Memória. Uma falha de watchdog sob rastreamento intenso desapareceu na repetição sem rastreamento. O KVM apresenta um conjunto filtrado de recursos de virtualização e o OVMF substitui o firmware da placa, então o ambiente não reproduziu o boot direto do Windows. |

## O que continua em aberto

A CPU anunciava MBEC por hardware de forma consistente, o firmware continha microcódigo compatível e os testes no Linux mostraram que o MBEC funcionava nas configurações exercitadas. O reset persistiu após tratar a inconsistência do AVX-512 e o erro da MADT em testes separados. Ainda faltam identificar o ponto exato da falha e o papel do silício da amostra de engenharia, do microcódigo, do firmware da placa ou da forma como o Hyper-V combina recursos de virtualização nessa plataforma.

O [guia de configuração](README.pt-BR.md) reproduz o boot que funcionou. A entrada alternativa desliga o Modo Seguro Virtual (VSM), o que torna proteções como Integridade da Memória e Credential Guard indisponíveis nesse boot.
