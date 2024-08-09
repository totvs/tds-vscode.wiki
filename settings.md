# Configurações

> Saiba mais sobre precedência de configurações em [User and Workspace Settings](https://vscode.readthedocs.io/en/latest/getstarted/settings/).

Para alterar o comportamento do _linter_, acesse as configurações da extensões ([Settings](https://code.visualstudio.com/docs/getstarted/settings)), acessando na árvore da visão _settings_, ``extensions + TOTVS``.

### Configurações `[4gl]` ou `[advpl]`

> A formatação para AdvPL está parcialmente implementada.

- `"files.encoding": "windows1252" | "windows1251"`

  Indica a codificação dos arquivos com código fonte. A codificação `windows1251` deve ser utilizada em fontes com _strings_ no alfabeto cirílico.

- `"editor.formatOnType": true | false`

  Habilita a formatação durante a digitação.

- `"editor.formatOnPaste": true | false`

  Habilita a formatação em blocos colados.

- `"editor.formatOnSave": true | false`

  Habilita a formatação ao salvar o arquivo.

- `"editor.formatOnSaveMode": "file" | "modifications"`

  Indica o modo de formatação ao salvar o arquivo.

- `"editor.insertSpaces": auto | false | true`

  Controla se o editor irá inserir espaços para tabulações. Se definido como `auto`, o valor será determinado com base no arquivo aberto.

- `"editor.tabSize": auto | number`

  Controla o tamanho de renderização da tabulação. Se definido como `auto`, o valor será determinado com base no arquivo aberto.

- `"files.trimTrailingWhitespace": false | true`

  Habilita a remoção de caracteres não significativos ao final da linha.

### Configurações `4gl.formatter` ou `advpl.formatter`

#### AdvPL

Não se aplica.

#### 4GL

Chaves específicas para formatação de fontes 4GL.

| Chave                                                  | Uso                                                               |
| ------------------------------------------------------ | ----------------------------------------------------------------- |
| `keywordsCase <upper \| lower \| ignore>`                | Coloca palavras-chaves em maiúsculas ou minúsculas. Padrão: `upper` |
| `stringStyle <double-quotes \| single-quotes \| ignore>` | Usar aspas simples ou duplas em strings. Padrão: ignore           |

### Exemplo com os valores padrão

> Arquivo `settings.json`

```JSON
{
  ...,
  "[advpl]": {
    "files.encoding": "windows1252",
    "editor.formatOnType": false,
    "editor.formatOnPaste": false,
    "editor.formatOnSave": false,
    "editor.formatOnSaveMode": "file",
    "editor.tabSize": 4,
    "editor.insertSpaces": false,
    "files.trimTrailingWhitespace": false,
  },
  "[4gl]": {
    "files.encoding": "windows1252",
    "editor.formatOnType": false,
    "editor.formatOnPaste": false,
    "editor.formatOnSave": false,
    "editor.formatOnSaveMode": "file",
    "editor.tabSize": 4,
    "editor.insertSpaces": false,
    "files.trimTrailingWhitespace": false,
  },
  "4gl.formatter": {
    "keywordsCase": "upper",
    "stringStyle": "ignore",
  }
  ...,
}
```

# Trilha (_breadcrumbs_)

Segue o padrão do **VS-Code**. Veja 

# Passagem de _mouse_ (_Show hover_)

![Hover[./hover-setup.png)

Os formatos disponíveis são:

| Opção | Comportamento |
| `off` | Desativa a apesentação. |
| `plain text` | Apresenta a documentação em um formato simples. |
| `markdown` | Apresenta a documentação formatada. |

> Para as duas últimas, `View > Text Editor > Hover: Enabled` deve estar habilitado.

## DSS: Cache

 Para mudar o comportamento,  acesse `File > Preference > Settings`, filtre por `totvsLanguageServer.editor` e localize `Totvs Language Server › Editor › Index: Cache`, configurando o comportamento

| Opção | Comportamento |
| ----- | ------------- |
| `off` | O _cache_  desligado. |
| `onMemory` | O _cache_ ligado e em memória. |
| `onDisk` | O _cache_ é armazenado em disco, para uso nas próximas sessões. |

A opção `off`, atuará somente nos fontes abertos para edição e o **DSS** terá  limitações em suas funcionalidades. A `onMemory`, o _cache_ é mantido em memória, sendo recriado a cada nova sessão de uso do **VS-Code**, com o  **DSS** totalmente funcional, incluindo arquivos não abertos para edição. A opção `onDisk`, persiste o _cache_ em disco, em diversos blocos (arquivos), procurando distribuir o custo de leitura/gravação (I/O) em disco e minimizando eventuais corrupções do _cache_.

> Devido ao escopo de atuação da opção `off` em relação as demais opções, os resultados das ações de navegações e de informação, podem variar para o mesmo fonte e elemento.


# Resultado de compilação

- `Sim`, pergunta a cada compilação em lote e abre a tabela de resultados.
- `Sim, sempre`, abre a tabela de resultados a cada compilação em lote.
- `Não`, pergunta a cada compilação em lote e não abre a tabela de resultados.
- `Não, sempre`, não abre a tabela de resultados.

# Compilação 

- `..| Clear Console Before Compile`: limpar o console antes de iniciar o processo
- `..| Ask Compile Result`: solicita se deseja ver a tabela de resultados da compilação
- `..| Generate PPO file`: gera o arquivo de pré-processamento (`PPO`)
- `..| Show pre compiler`: apresenta o um log mais detalhado do processo
- `..| Enable extension filter`: ativa o filtro para compilar apenas as extensões reconhecidas pelo editor e/ou plataforma **Protheus**
- `..| Extension Allowed`: lista de extensões permitidas
- `..| Show console on compile`: força a apresentação do console ao iniciar a compilação

