# TOTVS: Include Global

Indica a lista de pastas global para busca de arquivos de definição (_includes_). Essa lista é utilizada quando não informada a propriedade `includes` na definição de um servidor e também pelo [Linter](linter.md).

- Visão: `TOTVS: Servers`, menu de contexto, ação `Include`.

- Atalho: Não se aplica.

## Requisitos

- Sem restrições.

## Como Informar Pasta para Busca de Definições (_include_)

1. No menu de contexto da visão, acionar ação `Include`.
![Adicionar Servidor](./global-include.png)
1. Acione `Select Folder` e selecione a pasta que contém os arquivos de definição (`.CH`, `.TH` ou `.R`).
1. Repita a operação anterior para cada pasta.
1. Salve a lista de pastas.

A ordem de inserção das pastas, indica a ordem de busca. Caso o arquivo não seja encontrado, passa para a 2ª pasta e assim por diante.

A tela permite a adição até cinco pastas. Caso seja necessário mais pastas ou modificar a ordem depois de inserido, faça a edição diretamente no arquivo `servers.json`. Veja [Configurações das Definições](../servers.md#configurações-das-definições).
