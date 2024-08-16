# TDS: Geração de pacote de atualização (_patch_)

## Requisitos

- Servidor/ambiente conectado

> Recomenda-se que pastas e arquivos não contenham caracteres especiais e/ou acentuados e sempre em minúsculas de forma a manter a compatibilidade entre os diversos sistemas operacionais suportados pelo **TDS-VSCode** e seus componentes.
> Leia [Convenção para nomenclatura de File System em ambiente Linux](https://tdn.totvs.com/x/h8BICw).

## Geração de pacote de atualização (_patch_) a partir do RPO (_From RPO_)

Na visão `TOTVS: Servers`, acione o menu de contexto no servidor conectado e acione `Patch Generation (From RPO)` (`Ctrl` + `Shift` + `P` e execute `TOTVS: Patch Generation (From RPO)`.

- Aguarde a carga dos arquivos do inspetor de objetos;
- Selecione os arquivos que deseja colocar no pacote utilizando o campo de `Filtro`, digitando um padrão de seleção;
- Selecione os arquivos da lista da esquerda e mova-os para lista da direita acionando o ícone semelhante a uma seta para direita.
- Repita o processo, até que tenha selecionado todos os arquivos necessários
- Selecione o `diretório` onde o pacote será salvo
- Escolha o `nome do arquivo` do pacote de atualização (_patch_) desejado. Se não informado, o nome do arquivo será gerado com mesmo do RPO.
- Efetue e geração do pacote acionando `Gerar`.

![Patch Generate](./images/generate-patch-wizard.png)

Também pode-se preparar e importar um arquivo texto, onde cada linha representa um arquivo a ser adicionado ao pacote. É considerado somente o nome do recurso e este deve existir no _RPO_.

## Geração de pacote de atualização (_patch_) a partir de pastas (_From Folder_)

- Acione o menu de contexto sobre a pasta que contem os fontes a serem empacotados e acione `Generate Patch From m Folder)`;
- Selecione o `diretório` onde o pacote será salvo
- Escolha o `nome do arquivo` do pacote de atualização (_patch_) desejado. Se não informado, o nome do arquivo será gerado com mesmo do RPO.
- Efetue e geração do pacote acionando `Gerar`.
