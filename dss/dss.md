# TDS: Developer Support Subsystem (DSS)

O ***DSS*** (*Developer Support Subsystem*), é um sub-sistema que indexa alguns elementos (*tokens*) existentes nos códigos-fontes, permitindo a navegação rápida, assistente de assinatura, apresentação de ajuda/comentários e outros recursos.

Saiba nais a respeito em [Code Navigation](https://code.visualstudio.com/docs/editor/editingevolved).

## Requisitos

- *Linter* ativo.
- *DSS* em execução (inicio automático e em paralelo com o *Language Server*)

> Resultados podem ser parciais devido ao processo de indexação em andamento e/ou pelas configurações nas chaves [`totvsLanguageServer.editor.index.cache`](../settings.md#navegação-dss) e [`totvsLanguageServer.editor.linter.behavior`](../settings.md#linter).
>
>
> Recomenda-se que pastas e arquivos não contenham caracteres especiais e/ou acentuados e sempre em minúsculas de forma a manter a compatibilidade entre os diversos sistemas operacionais suportados pelo **TDS-VSCode** e seus componentes.
> Leia [Convenção para nomenclatura de File System em ambiente Linux](https://tdn.totvs.com/x/h8BICw).

<!-- |        | Funcionalidades futuras |
| ------ | -------------- |
|        | Destaque visual para código isolado por `#ifdef`. |
|        | Strings de tradução (visualização e edição). |
|        | Suporte a AdvPL/Asp (congelado) | -->

## Funcionalidades

Nas sessões abaixo, apresentamos as funcionalidades de navegação suportadas em projetos baseados nas linguagens **TOTVS**.

### [Navegação rápida (*Quick file navigation*)](https://code.visualstudio.com/docs/editor/editingevolved#_quick-file-navigation)

Acionamento: `Ctrl+P` ou `F1` (iniciar com vazio) e inicie a digitação para o filtro por nome do arquivo.

![Quick File Navigation](./quick-file-navigation.gif)

### [Trilha (*Breadcrumbs*)](https://code.visualstudio.com/docs/editor/editingevolved#_breadcrumbs)

Você pode ativar ou desativar a trilha pela propriedade `breadcrumbs.enabled` e o seu comportamento pelo bloco `breadcrumbs`. Veja também [Settings](../settings.md#breadcrumbs).

![Breadcrumbs](./breadcrumbs.gif)

### [Ir para definição (*Go to definition*)](https://code.visualstudio.com/docs/editor/editingevolved#_go-to-definition)

Acionamento: `Ctrl`+`Click` (abre) ou `Ctrl`+`Alt`+`Click` (abre ao lado) ou `F12` sobre uma chamada de função ou variável.

![Go to Definition](./go-to-definition.gif)

### [Ir para um símbolo (*Go to symbol*)](https://code.visualstudio.com/docs/editor/editingevolved#_go-to-symbol)

Acionamento: `Ctrl`+`Shift`+`O` ou `F1` (iniciar com `@`) e inicie a digitação para o filtro por nome do simbolo.

![Go to Symbol](./go-to-symbol.gif)

Se informar `@:`, os elementos serão agrupados.

![Go to Symbol (grouped by category)](./go-to-symbol-grouped.gif)

### [Abrir símbolo por nome (*Open symbol by name*)](https://code.visualstudio.com/docs/editor/editingevolved#_open-symbol-by-name)

Atalaho: `Ctrl+T` ou `F1` (iniciar com `#`) e inicie a digitação para o filtro por nome do símbolo.

![Open Symbol by Name](./open-symbol-by-name.gif)

### [Visualizar (*Peek*)](https://code.visualstudio.com/docs/editor/editingevolved#_peek)

Acionamento: `Alt+F12` sobre uma chamada de função ou variável.

![Peek](./peek.gif)

### [Passagem de *mouse* (*Show hover*)](https://code.visualstudio.com/api/language-extensions/programmatic-language-features#show-hovers)

Acionamento: Passe o ponteiro do *mouse* sobre o item a ser visualizado.

![Hover](./hover.gif)

Para ajustar o comportamento ajuste o bloco `editor.hover` e o formato de apresentação, ajustando a propriedade `totvsLanguageServer.editor.hover`. Veja também [Settings](../settings.md#edição).

### [Mostrar definições de um símbolo (*Show definitions of a symbol*)](https://code.visualstudio.com/api/language-extensions/programmatic-language-features#show-definitions-of-a-symbol)

Acionamento: `Ctrl+<passagem ponteiro do mouse>` sobre o item a ser visualizado. Se este ficar destacado com um sublinhado, pode ir para definição acionando `Ctrl+<acionamento do mouse>`.

![Hover + Ctrl](./hover-show-symbol.png)

### [Assistente de assinatura em funções (*Signature help*)](https://code.visualstudio.com/api/language-extensions/programmatic-language-features#help-with-function-and-method-signatures)

Acionamento: Automático ao acionar `(` após um identificador de função/método ou `Ctrl`+`Shitf`+`Space`, na lista de argumentos.

![Signatture Help`](./signarure-help.gif)

> Funciona apenas para funções/métodos, cujo fonte esteja no seu projeto ou para funções/métodos AdvPL binários (definidas no núcleo da linguagem).

### [Informação/Referências (*Reference information*)](https://code.visualstudio.com/docs/editor/editingevolved#_reference-information)

![References Information](./reference-information.png)

> Em **métodos** o valor apresentado pode não ser preciso.

Acionamento: Ativação efetuada pela configuração `editor.codeLens`, sendo que o padrão é ativado.

Para configurar somente para fontes **TOTVS**, ajuste a propriedade  `totvsLanguageServer.editor.codeLens`. Veja também [Settings](./settings.md).

## Cache de navegação

> Usuários `Git`, `SVN`, `CVS` e similares: O conteúdo da pasta `.vscode/.advpl` é inicializado a cada sessão do **VS-Code**, portanto, recomenda-se ignorar essa pasta nos processos de versionamento.

Por padrão, a extensão utiliza um *cache* em memória, que é gerado na inicialização da extensão. Em alguns casos, pode ser interessante manter esse *cache* entre sessões, ou seja, ter um *cache* persistente. Para mudar  o comportamento ajuste a propriedade `totvsLanguageServer.editor.index.cache`. Veja também [Edição](../settings.md#editor).

| Opção | Comportamento |
| ----- | ------------- |
| `off` | O _cache_ desligado. |
| `onMemory` | O _cache_ ligado e em memória. |
| `onDisk` | O _cache_ é armazenado em disco, para uso nas próximas sessões. |

A opção `off`, atuará somente nos fontes abertos para edição e o **DSS** terá  limitações em suas funcionalidades. A `onMemory`, o _cache_ é mantido em memória, sendo recriado a cada nova sessão de uso do **VS-Code**, com o  **DSS** totalmente funcional, incluindo arquivos não abertos para edição. A opção `onDisk`, persiste o _cache_ em disco, em diversos blocos (arquivos), procurando distribuir o custo de leitura/gravação (I/O) em disco e minimizando eventuais corrupções do _cache_.

> Devido ao escopo de atuação da opção `off` em relação as demais opções, os resultados das ações de navegações e de informação, podem variar para o mesmo fonte e elemento.

## Ignorar pastas e arquivos

### Definição

`.tdsindexignore` é um arquivo dentro da pasta do projeto (ou sub-pastas) que ignora/impede que os arquivos sejam indexados, lembrando que essa configuração afetará os resultados da [funcionalidades do DSS](#funcionalidades).

O uso do `.tdsindexignore` é similar aos usados em outras extensões/aplicativos, tais como, `.gitignore`, `.vscodeignore` e outros.

### Sintaxe

- O `.tdsindexignore` pode ser colocado em qualquer pasta ou sub-pasta, sendo que será aplicado de forma recursiva na pasta e sub-pastas, onde esta armazenado;

- Cada linha do arquivo, é formado por uma *string* que representa o padrão de nome de pastas e arquivos que serão ignorados ou não. Para formar o padrão, use:

| Curinga | Uso |
| - | - |
| `?` | Um caractere desconhecido. |
| `*` | Um ou mais caracteres desconhecidos. |
| `.` | Pasta corrente. |
| `@<regex>` | Expressão regular [`Perl`](https://perldoc.perl.org/perlre). |
| `!<exp>` | Nega a expressão, forçando o processamento do arquivo. |

Notas:

- A aplicação dos padrões de seleção não são sensíveis a caixa (maiúsculas e minúsculas).
- Informe primeiro as regras mais restritivas.
- Ao colocar o arquivo `.tdsindexignore` em uma pasta, este será aplicado na pasta onde foi criado e em suas sub-pastas.
- Linhas em branco não tem efeito.
- Evite usar acentos e caracteres especiais.

### Exemplos de Uso

#### Área de trabalho

```text
root
  \- api
  |  |- .tdsindexignore
  |  |- api_product.prw
  |  |- api_customer.prw
  |  |- api_order.prw
  |  |- api_my_test.prw
  |  |- dbacess1.prw
  |  |- dbacess2.prw
  \- app
  |  |- app.prw
  |  |- utils.prw
  |  |- dbacess1.prw
  |  |- dbacess2.prw
  |  |- app_my_test.prw
  \- test
  |  | .tdsindexignore
  |  \- unit
  |  |  |- test_product.prw
  |  |  |- test_customer.prw
  |  |  |- test_order.prw
  |  \- integration
  |     |- customer.prw
  |     |- product.prw
  |     |- order.prw
  |- .tdsindexignore
```

`root/.tdsindexignore`

```text
test
dbacess?.prw
```

- A linha `test` e suas sub-pastas serão ignoradas.
- Arquivos `dbacess`, seguido de um caractere e em qualquer pasta será ignorado

`root/api/.tdsindexignore`

```text
!api_my_test.prw
```

- A pasta `api` e  sub-pastas serão ignoradas
- Exceto o arquivo `api_my_test.prw`

`root/test/.tdsindexignore`

``text
!unit/*.*
``

- Cria uma exceção a regra em `root/.tdsindexignore`, não ignorando arquivos na pasta `unit`.
