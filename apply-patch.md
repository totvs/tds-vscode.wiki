# TDS: Aplicando de pacotes de atualização (_patch_)

Auxilia no processo de aplicação de pacotes de atualização (_patches_).

# Requisitos

- servidor/ambiente conectado
- usuário autenticado (se requerido)
- acesso ao RPO exclusivo

> Recomenda-se que pastas e arquivos não contenham caracteres especiais e/ou acentuados e sempre em minúsculas de forma a manter a compatibilidade entre os diversos sistemas operacionais suportados pelo **TDS-VSCode** e seus componentes.
> Leia [Convenção para nomenclatura de File System em ambiente Linux](https://tdn.totvs.com/x/h8BICw).

## Visualização do conteúdo do pacote

Acione duplo-click no pacote que esta na árvore de projetos ou o menu ``File | Open File ...`` e selecione o pacote a ser aberto (não precisa estar na árvore de navegação).

## Via assistente do servidor

Acesse a visão de ``Servidores``, acione "Aplicar Pacote" no menu de contexto do servidor-alvo e no assistente apresentado, selecione o(s) arquivo(s) de pacotes de atualização que serão aplicados.

> Atalho para a abertura do assistente: `Ctrl` + `Shift` + `P`, selecione `TOTVS: Patch Apply`.

![Abertura do Assistente](./images/open-wizard.png)

## Via seleção de arquivo

Na visão `Explorer`, selecione um (ou mais) pacotes de atualizações, acione menu de contexto. `Patches Operations` e `Patch Apply`. O assistente de aplicação será aberto, já com os arquivos. Siga com os procedimentos acima.
