# Resolução de Problemas

> [!ALERT]
> O **VS-Code** pode apresentar problemas em suas funcionalidades em sistemas operacionais da linha **Windows Server**. Veja os requisitos para uso em [Requirements](https://code.visualstudio.com/docs/supporting/requirements).

## Antes de abrir um novo **Chamado (_Issue_)**

 Verifique se a extensão esta atualizada executando o comando `Manage | Check for Update..` e se necessário, faça as atualizações e refaça a operação que esta gerando uma ocorrência.

Veja na lista de ocorrências, em uma das sessões abaixo, se ela é conhecida e a possível solução.

* [Gerais](./general.md)
* [Depuração](./debugger.md)
* [TDS-Replay](./replay)

 Caso não localize uma solução ou a mesma não funcionar, abra um novo **Chamado** e adicione o maior número de informações possíveis para ajudar a identificar a causa do problema. Veja [Informações importantes ao abrir uma chamado](#informações-importantes-ao-abrir-um-chamado).

> **Chamados** abertos sem as informações requeridas, podem não ser analisados até que sejam complementados.

## Gerando Informações sobre a ocorrência

> [!CAUTION]
> Não utilize ambientes, nem usuários/senhas reais de produção durante a geração de informações sobre a ocorrência. Informações sensíveis podem ser gravadas no arquivos de logs gerados.

Se a sua ocorrência não estiver listado ou as soluções não sortiram efeito, será necessário analisá-lo. Para isso precisamos saber de detalhes de seu ambiente para que possamos melhor atende-lo.

## Informações importantes ao abrir um Chamado

Para auxiliar na identificação de uma ocorrência, ao abrir **Chamado** informe:

* Versão do **VS Code** e da extensão **TDS-vscode**
* Versão do **RPO (LIB)** e do **TOTVS Server**

Se possível, anexe os logs de apoio do **TDS VS Code** e do **Protheus Server**. Veja [Geração logs](#geração-logs).

### Versão do **VS Code**

Para obter os dados do **VS Code** acione: `Help > About`, obtendo algo semelhante a:

```text
Version: 1.44.0 (user setup)
Commit: 2aae1f26c72891c399f860409176fe435a154b13
Date: 2020-04-07T23:31:18.860Z
Electron: 7.1.11
Chrome: 78.0.3904.130
Node.js: 12.8.1
V8: 7.8.279.23-electron.0
OS: Windows_NT x64 10.0.18362
```

### Versão da extensão **TDS-VSCode**

Para obter os dados da extensão **TDS-VScode** instalada selecione a visão _Extensions_ ( `Ctrl` + `Shift` + `X` ) e localize a extensão `TDS-VSCode`.

![TDS-VScode extension version](images/tds-vscode-version.PNG)

### Versão do **RPO (LIB)** e do **TOTVS Server**

Para obter os dados do **RPO (LIB)** e do **TOTVS Server**, de qualquer ponto de execução de um **RPO** (acessado através de um _SmartClient_), acione `Shift` + `F6` e exporte as informações, obtendo algo semelhante a:

```text
Informações do TOTVS Server
Tipo do servidor;Console
TOTVS Server Build;7.00.191205P-20200220
TOTVS Server version;19.3.0.2
Servidor 64 bits;Sim
Servidor Unix;Não
```

```text
Informações da LIB
Versão da Lib;20200214
Data da Lib;20200219_175422
ID da Lib;b295223920b2c697853f41b83b109a3830d997d2
Release;12.1.025
HardLock;2014
Versão do License Server;3.0.3
Versão do Protheus;TOTVS Serviços
Dicionário no banco de dados;Sim
```

## Geração de logs

Para gerar os logs do **TDS-VSCode**, adicione as linhas abaixo, no arquivo [`settings.json`](../settings.md#language-server-ls-e-debug-adapter-da) dentro da pasta `.vscode` de seu projeto aberto.

```json
...
"totvsLanguageServer.launch.args": [
    "--log-file=totvsls.log",
    "--record=totvsls"
]
...
```

> Reinicie o **VS Code** após esta configuração para que surta efeito.

Os arquivos `totvsls.log`, `totvsls_in.log` e `totvsls_out.log` serão gerados na raiz do projeto aberto.

Se o problema for relacionado a depuração, além dos logs gerais deve ser gerado o log específico de depuração. Adicione a linha abaixo, na seção `configurations` em seu arquivo `launch.json` dentro da pasta `.vscode` de seu projeto aberto.

```json
...
"configurations": [
  {
    "type": "totvs_language_debug",
    ...
    "logFile": "${workspaceFolder}\\dap.log"
  }
],
...
```

O arquivo `dap.log` será gerado na raiz do projeto aberto.
