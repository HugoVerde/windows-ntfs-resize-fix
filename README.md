# Como liberar espaço no Windows para dual boot com Linux

![Windows](https://img.shields.io/badge/Windows-NTFS-0078D4) ![GParted](https://img.shields.io/badge/GParted-Live-green) ![Linux](https://img.shields.io/badge/Linux-Dual%20boot-FCC624)

Relato de uma solução para um problema de redimensionamento de partições NTFS: o Windows permitia liberar apenas alguns GiB, apesar de haver centenas de GiB livres, e o GParted falhava com o erro `extra cluster in $Bitmap`.

Resolvi o problema sem formatar ou reinstalar o Windows, utilizando `chkdsk /f`, `ntfsresize` e GParted Live.

## Sumário

- [Contexto](#contexto)
- [Tentativas que não resolveram](#tentativas-que-não-resolveram)
- [Preparação](#preparação)
- [Diagnóstico](#diagnóstico)
- [Correção do NTFS](#correção-do-ntfs)
- [Verificação e simulação](#verificação-e-simulação)
- [Redimensionamento](#redimensionamento)
- [Resultado](#resultado)
- [Referências](#referências)

## Contexto

Durante a preparação de um dual boot com Arch Linux, encontrei a seguinte situação:

| Informação | Valor |
| --- | --- |
| Sistema operacional | Windows 11 |
| SSD | 1 TB |
| Sistema de arquivos | NTFS |
| Tamanho original da partição C: | 953,22 GiB |
| Espaço livre inicial | Aproximadamente 640 GiB |
| Redução permitida pelo Windows | 4.423 MiB (aprox. 4,3 GiB) |
| Espaço desejado para Linux | 512 GiB |

O Gerenciamento de Disco informava que não era possível reduzir o volume além da posição de arquivos não movíveis. Isso não significa necessariamente falta de espaço livre.

## Tentativas que não resolveram

Antes de encontrar a solução, investiguei a desativação da Proteção do Sistema, da memória virtual e da hibernação, a exclusão do USN Journal e a consulta ao evento 259 do Windows. Nenhuma dessas abordagens resolveu completamente o problema no meu caso.

Não recomendo excluir pontos de restauração ou o USN Journal, nem desativar a memória virtual, como primeira medida. Essas ações têm consequências e não corrigem necessariamente inconsistências do NTFS.

## Preparação

> [!WARNING]
> Faça backup dos arquivos importantes, preferencialmente em outro dispositivo ou na nuvem. Redimensionar ou reparar partições pode causar perda de dados. Um ponto de restauração do Windows não substitui um backup. Não interrompa operações de reparação ou redimensionamento.

No PowerShell como administrador, execute:

```powershell
chkdsk C: /scan
manage-bde -status C:
powercfg /h off
```

- `chkdsk /scan`: verifica o NTFS online. No meu caso, informou que não havia problemas.
- `manage-bde`: verifica o BitLocker. Minha unidade estava totalmente descriptografada. Se a sua estiver criptografada, não siga diretamente para o redimensionamento deste tutorial; prepare a unidade conforme a documentação do BitLocker.
- `powercfg /h off`: desativa a hibernação e a inicialização rápida.

Baixe o [GParted Live](https://gparted.org/download.php) e grave a ISO em um pendrive, por exemplo, usando o [Rufus](https://rufus.ie/). A gravação apaga o conteúdo do pendrive.

Usei MBR, BIOS ou UEFI, FAT32, sem persistência e modo ISO. Essas configurações são do pendrive, não do SSD. Podem variar conforme o computador.

Inicialize pelo pendrive. Se houver problemas de renderização, tente **GParted Live (Safe graphic settings)**. Esse modo ajudou a contornar um problema gráfico no meu caso, mas não corrigiu o NTFS.

## Diagnóstico

A primeira tentativa de redução pelo GParted falhou durante a verificação do sistema de arquivos, antes de concluir o redimensionamento.

No terminal do GParted Live, identifique a partição do Windows:

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

> [!IMPORTANT]
> Nos exemplos, `/dev/sda3` é a partição NTFS do meu Windows. No seu computador, ela pode ter outro identificador, como `/dev/nvme0n1p3`. Confirme o dispositivo correto e certifique-se de que a partição esteja desmontada antes dos testes.

Execute a consulta de redimensionamento (sem alterar o volume):

```bash
sudo ntfsresize -i -v /dev/sda3
```

Encontrei mensagens como estas (trechos do diagnóstico):

```text
Cluster accounting failed ... extra cluster in $Bitmap
Filesystem check failed! Totally 2556863 cluster accounting mismatches.
ERROR: NTFS is inconsistent. Run chkdsk /f on Windows then reboot it TWICE!
```

O `$Bitmap` registra quais clusters do NTFS estão ocupados ou livres. O `ntfsresize` detectou 2.556.863 divergências na contabilidade de clusters e recusou a operação.

Isso ocorreu mesmo após o `chkdsk /scan` ter informado que não havia erros. Não determinei por que a verificação online não detectou essas inconsistências.

## Correção do NTFS

Retorne ao Windows e abra o PowerShell como administrador:

```powershell
chkdsk C: /f
```

Se o Windows solicitar o agendamento da verificação, digite `S` (ou `Y` em inglês) e confirme.

1. Reinicie e deixe a reparação terminar sem interrompê-la.
2. Entre normalmente no Windows.
3. Reinicie novamente e entre no Windows pela segunda vez, conforme a orientação do `ntfsresize`.
4. Volte ao GParted Live pelo pendrive.

Após a reparação, o limite de redução pelo Gerenciamento de Disco subiu para aproximadamente 19 GiB. Ainda não era suficiente para meu objetivo.

## Verificação e simulação

Repita a consulta:

```bash
sudo ntfsresize -i -v /dev/sda3
```

Desta vez, a verificação terminou sem as divergências do `$Bitmap` e informou um tamanho mínimo de aproximadamente 293 GiB.

Antes de aplicar qualquer alteração, simule o redimensionamento. Este foi o comando utilizado no meu caso:

```bash
sudo ntfsresize -n -s 473753976832 /dev/sda3
```

- `-n`: simulação sem gravação no volume.
- `-s`: tamanho desejado do sistema de arquivos; neste exemplo, expresso em bytes, aproximadamente 441,22 GiB.

Adapte o tamanho à sua partição, deixando espaço livre suficiente para o Windows. O resultado esperado é:

```text
The read-only test run ended successfully.
```

> [!CAUTION]
> Se o diagnóstico ou a simulação ainda apresentar erros, não force o redimensionamento. Não remova o parâmetro `-n` para executar a redução manualmente: o GParted também precisa ajustar a tabela de partições. Uma simulação bem-sucedida não garante que a operação real será isenta de falhas.

## Redimensionamento

Na interface gráfica do GParted:

1. Selecione a partição principal do Windows.
2. Clique em **Redimensionar/Mover**.
3. Preserve o início da partição (no meu caso, espaço livre precedente igual a zero).
4. Defina o novo tamanho e mantenha o alinhamento em MiB.
5. Confirme e revise a fila de operações.
6. Aplique somente a redução pretendida.

Utilizei estes valores para liberar exatamente 512 GiB:

| Campo | Valor (MiB) |
| --- | ---: |
| Espaço livre precedente | 0 |
| Novo tamanho | 451807 |
| Espaço livre seguinte | 524288 |

`512 × 1024 = 524288 MiB`. Os valores são específicos da minha partição original de 976095 MiB.

Preserve as partições EFI, Microsoft Reserved e de recuperação. Deixe o espaço destinado ao Linux não alocado até a instalação.

Não desligue, reinicie ou retire o pendrive durante a operação. Se ocorrer um erro, consulte e salve os detalhes antes de tentar novamente.

## Resultado

O GParted informou que todas as operações foram concluídas com sucesso.

| Informação | Antes | Depois |
| --- | ---: | ---: |
| Partição do Windows | 953,22 GiB | 441,22 GiB |
| Espaço não alocado para Linux | Praticamente zero | 512 GiB |

O Windows voltou a inicializar normalmente e apresentou aproximadamente 140 GiB livres na unidade C:. Não foi necessário reinstalá-lo.

Antes de instalar o Linux, confirme a inicialização do Windows e deixe eventuais verificações automáticas terminarem. Se tiver desativado recursos como a Proteção do Sistema ou a memória virtual durante os testes, restaure suas configurações. A hibernação pode permanecer desativada no dual boot, especialmente se você pretende acessar o NTFS pelo Linux.

## Conclusão

No meu caso, o caminho que funcionou foi:

```text
Diagnóstico com ntfsresize
        ↓
Reparação com chkdsk /f
        ↓
Duas inicializações no Windows
        ↓
Nova verificação e simulação
        ↓
Redimensionamento pelo GParted
        ↓
Teste de inicialização do Windows
```

Este relato não é uma solução universal. O bloqueio de redução do Windows pode ter outras causas, e não confirmei qual arquivo não movível causava o limite inicial. O que consegui identificar e corrigir foi a inconsistência do NTFS que impedia o GParted de prosseguir.

## Referências

- [Microsoft — CHKDSK](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/chkdsk)
- [Microsoft — Reduzir um volume básico](https://learn.microsoft.com/en-us/windows-server/storage/disk-management/shrink-a-basic-volume)
- [GParted — Manual oficial](https://gparted.org/display-doc.php?name=help-manual)
- [Arch Linux — Manual do ntfsresize](https://man.archlinux.org/man/ntfsresize.8)
