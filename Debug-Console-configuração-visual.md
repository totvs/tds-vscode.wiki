![Debug Console](debug-console.png)

A visão _Debug Console_ pode ter o seu visual modificado através da seleção de temas (`Ctrl+K Ctrl+T`) e refinado através da configuração do arquivos _settings.json_ da área de trabalho (_workspace_) ou do usuário (_user_), usando as identificações (chaves) de um  terminal do tipo integrado (_integrated-terminal_). Todas as chaves podem reconhecidas podem ser vistas em [_Theme color: integrated-terminal-colors_](https://code.visualstudio.com/api/references/theme-color#integrated-terminal-colors).

O *TDS-VSCode* usa as seguintes chaves para destacar algunas elementos:

* `terminal.ansiCyan`, para destacar a hora da ocorrência
* `terminal.ansiGreen`, para destacar informações (_INFO_)
* `terminal.ansiYellow`, para destacar avisos (_WARN_)
* `terminal.ansiRed`, para destacar erros (_ERROR_)
* `terminal.ansiBlack`, para a mensagem

 As demais chaves, são aplicadas conforme de acordo com uso do *VSCode*.

## Exemplo de configuração

Na imagem abaxo, vemos o *VSCode* usando o tema _Abyss_ e o texto fica ilegível.

![Debug Console](debug-console-abyss.png)

Para ajustar o texto, adicionamos no arquivos _settings.json_:

```json
{
    ...
    "workbench.colorCustomizations": {
        "terminal.ansiBlack": "#f09f9f",
        "[Abyss]": {
            "terminal.ansiBlack": "#cccccc"
        }
    }
    ...
}
```

E as mensagens passam a ficar visiveis.

![Debug Console](debug-console-abyss-ok.png)

> Dica: Se passar o ponteiro do _mouse_ sobre o código de cor, lhe será apresentado uma paleta para seleção da cor.

No exemplo acima, foi modificado para a cor salmão como padrão para todos os temas e um cinza claro quando o tema for _Abyss_. Você pode definir quantas configurações desejar para cada tema.

![Debug Console](debug-console-default.png)
