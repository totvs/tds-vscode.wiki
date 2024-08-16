# Configurações

Através das configurações do **VSCode** é possível alterar comportamentos do **TDS-VSCode**.

> Saiba sobre precedência de configurações e outras funcionalidades associadas a configuração em [User and Workspace Settings](https://code.visualstudio.com/docs/getstarted/settings).

Os valores informados nas configurações abaixo são os valores padrão, podendo ser alterados pelo usuário.

## Chaves Obsoletas

As chaves abaixo estão obsoletas e serão removidas em versões futuras. Isso pode acontecer em função de não ser mais necessário ou por outras razões.

```json
{
  //Pergunta sobre apresentação de tabelas de com resultados de compilação.
  //Use totvsLanguageServer.showCompileResult
  "totvsLanguageServer.askCompileResult": true,

}
```

## Formatação de Código

```json
{
  //Formatação de código 4l
  "4gl.formatter": {
  //Coloca as palavras chaves da linguagem na caixa indicada.
  // - upper: Maiúsculas
  // - lower: Minúsculas
  // - ignore: Manter original
  "keywordsCase": "upper",
  //Indica como as strings devem ser informadas
  // - double-quotes: String entre aspas duplas
  // - single-quotes: String entre aspas simples
  // - ignore: String mantida como informada
  "stringStyle": "ignore"",
}
```	

## Código de Página de Arquivos fontes 

> Obsoletos. Veja [Edição: AdvPL](#advpl).

```json 
{
  //Pergunta se deve trocar a codificação de arquivos de fonte para CP-1252.
  "totvsLanguageServer.askEncodingChange": true,
  //Determina o código de página de arquivos de fontes.
  // - cp1252: Recomendado para uso geral
  // - cp1251: Recomendado para uso com alfabeto cirílico.
  "totvsLanguageServer.filesystem.encoding": "cp1252",
}
```

## Compilação

```json 
{
  //Limpa o console antes de iniciar o processo de compilação.
  "totvsLanguageServer.clearConsoleBeforeCompile": false,

  //Confirma compilação com erros/avisos
  "totvsLanguageServer.compilation.commitWithErrorOrWarning": false,

  //Gera arquivo de pré-processamento.
  "totvsLanguageServer.compilation.generatePpoFile": false,

  //Apresenta o comando de compilação detalhado.
  "totvsLanguageServer.compilation.showPreCompiler": false,

  //Pasta de trabalho para compilação.
  "totvsLanguageServer.compilation.tempDir": "",

  //Habilita a aplicação de filtros na compilação em lote.
  "totvsLanguageServer.folder.enableExtensionsFilter": true,

  //Lista de extensões permitidas para compilação. 
  //Quando aplicação de filtros estiver ativado, somente as extensões listadas serão compiladas.
  "totvsLanguageServer.folder.extensionsAllowed": [
    ".PRW",
    ".PRX",
    ".PRG",
    ".PPX",
    ".PPP",
    ".TLPP",
    ".APW",
    ".APH",
    ".APL",
    ".AHU",
    ".TRES",
    ".PNG",
    ".BMP",
    ".RES",
    ".4GL",
    ".PER",
    ".JS",
    ".RPTDESIGN"
  ],

  //Indica se deve apresentar a tabela de resultados da compilação em lote.
  // - true: Pergunta a cada compilação em lote.
  // - false: Não apresenta a tabela de resultados.
  // - yesAlways: Sempre apresenta a tabela de resultados.
  // - noAlways: Nunca apresenta a tabela de resultados.
  "totvsLanguageServer.showCompileResult": true

  //Muda o foco para o log console durante compilação. 
  "totvsLanguageServer.showConsoleOnCompile": true
}
```

## Depuração e execução

```json {
  //Navegador web a ser utilizado para execução e depuração WebApp.
  "totvsLanguageServer.web.navigator": "",

  //Lista de argumentos a ser passados na linha de comando de execução do navegador web especificado, permitindo a personalização da execução.
  "totvsLanguageServer.web.arguments": []
}
```

## Edição

```json 
{
  //Indica qual processo de auto completar deve ser utilizado.
  // -Off: Desliga o auto completar
  // -Basic: Utilizado o processo do VS-Code
  // -LS: Utiliza o Language Server para auto completar.
  "totvsLanguageServer.editor.autocomplete": "LS",

  // Controla a ativação de `CodeLens` (detalhamento) sobre o fonte
  "totvsLanguageServer.editor.codeLens": true,

  // Controla como a apresentação é exibida ao passar o mouse.
  // - off: Desliga essa funcionalidade
  // - plaintext: Texto bruto
  // - markDown: Texto formatado via Markdown
  "totvsLanguageServer.editor.hover": "markdown",

  // Cache de navegação (DSS) persistente
  // - off: Desliga o cache
  // - onMemory: Cache em memória
  // - onDisk: Cache em disco
  "totvsLanguageServer.editor.index.cache": "off",


  //Configuração específicas para linguagens suportadas e suas derivadas
  [advpl | advpl-asp | 4gl]: {
    //Força o uso de código de página dos arquivos fontes.
    // - windows1252: Recomendado para uso geral. Equivale ao CP1252.
    // - windows1251: Recomendado para uso alfabeto cirílico. Equivale ao CP1251.
    "files.encoding": "windows1252"

    //Habilita a formatação durante a digitação.
    "editor.formatOnType": false,

    //Habilita a formatação em blocos no momento que são colados.
    "editor.formatOnPaste": false,

    //Habilita a formatação ao salvar o arquivo.
    "editor.formatOnSave": false,

    //Indica o modo de formatação ao salvar o arquivo.
    // - file: Arquivo todo.
    // - modifications: Somente partes modificadas.
    "editor.formatOnSaveMode": "file",

    //Controla se o editor irá inserir espaços para tabulações.
    // - auto: Será determinado com base no arquivo aberto.
    // - false: Não trocar tabulação por espaços.
    // - true: Trocar tabulação por espaços.
    "editor.insertSpaces": true,

    //Controla o tamanho de renderização da tabulação.
    // - auto: Valor será determinado com base no arquivo aberto.
    // - number: Valor numérico indicando o tamanho da tabulação.
    "editor.tabSize": 4

    //Remove caracteres não significativos ao final da linha.
    "files.trimTrailingWhitespace": false

    //Insere um final de linha no final do arquivo, se necessário.
    "files.insertFinalNewline": true,

    //Caracteres de fim de linha (independe do sistema operacional).
    "files.eol": "\r\n",

    //Habilita a sintaxe destacada baseado na semântica da linguagem.
    "editor.semanticHighlighting.enabled": true

}
```	

## _Linter_

```json 
{
  //Controla quando o _linter_ deve ser executado.
  // - enable: Aplicar em todos os arquivos fontes da área de trabalho 
  // - enableOnlyOpenFiles: Somente nos arquivos abertos (em edição)
  // - disable: Desliga o _linter_
  "totvsLanguageServer.editor.linter.behavior": "enableOnlyOpenFiles",
  //Lista de pastas para busca de arquivos de definição ("includes").
  //Não edite. Atualização automática.
  "totvsLanguageServer.editor.linter.includes": [],

```

## Log e notificações

```json 
{
  //Nível da notificação a ser apresentada.
  // - none: Nenhuma notificação
  // - only errors: Somente notificações de erros
  // - errors and warnings: notificações de erros e avisos
  // - errors warnings and infos: notificações de erros, avisos e informações
  // - all: Todas as notificações
  "totvsLanguageServer.editor.show.notification": "none"
```

## Navegação (DSS)

```json
{
  //Controla a apresentação de assistente de assinatura.
  "totvsLanguageServer.editor.signatureHelp": "true"
}
```

## Diversos
```json	
{
  //Código de localização para datas e números, a ser utilizada em algumas interfaces.
  // (vazio): Usa o padrão do VS-Code, conforme o idioma usado no mesmo.
  // Valores mais comuns:
  // - pt: Formato português (europeu)
  // - pt-BR: Formato brasileiro
  // - ru: Formato russo
  // Veja também: 
  // - https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Intl
  // - https://www.rfc-editor.org/bcp/bcp47.txt
  "totvsLanguageServer.formatLocale": "",

  //Controla a apresentação de cabeçalho no log do LS.
  "totvsLanguageServer.showBanner": true,

  //Indica se o último servidor conectado em sessão anterior, seja reconectado em um nova sessão. 
  "totvsLanguageServer.reconnectLastServer": true

  //Controla a apresentação do uso do LS. Ao desativar, será apresentado relatório.
  "totvsLanguageServer.usageInfoConfig": false

  //Controla o local onde o arquivo de servidores (server.json) é armazenado. Se `false`, armazena na área do usuário, se `true` na área de trabalho.
  "totvsLanguageServer.workspaceServerConfig": false

}
```

## _Language Server_ (LS) e _Debug Adapter_ (DA)

Configurações especificas para depuração. Use somente sob orientação.

```json
{
  // Lista de argumentos para o LS.
  // - --log-file=<filename>.log: arquivo para gravação do log
  // - --verbose: Habilita o modo prolixo (mais detalhado)
  // - --wait-for-attach=<number>: atrasa a inicialização
  // - --debug-ls: detalhes de depuração do LS
  // - --trace-compile: detalhes de depuração da compilação/linter
  // - --log-file-append=<filename>.log: arquivo de gravação de log entre sessões.
  "totvsLanguageServer.launch.args": []

  //Controla a visualização da comunicação (troca de mensagens) com o DA.
  // - off: Desliga a exibição
  // - message: Exibe mensagens de comunicação
  // - verbose: Exibe mensagens de comunicação e dados de depuração
  "totvsLanguageServer.trace.debug": "off",

  //Controla a visualização da comunicação (troca de mensagens) com o LS.
  // - off: Desliga a exibição
  // - message: Exibe mensagens de comunicação
  // - verbose: Exibe mensagens de comunicação e dados de depuração
  "totvsLanguageServer.trace.server": "off"
}
```
## WebMonitor

```json	
{
  //Informa a URL de acesso ao WebMonitor. Se não informada será utilizado o endereço do servidor corrente.
  "totvsLanguageServer.url.webMonitor": ""
}
```