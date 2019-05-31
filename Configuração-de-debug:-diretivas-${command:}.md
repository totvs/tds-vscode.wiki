# Configuração de debug: diretivas ${command:}

    {
        "type": "totvs_language_web_debug",
        "request": "launch",
        "name": "Totvs Language Debug",
        "program": "${command:AskForProgramName}",
        "programArguments": "${command:AskForProgramArguments}",
        "cwb": "${workspaceFolder}",
        "smartclientUrl": "<http://localhost:8080>"
    }

Em uma definição de um executor de depuração, você pode utilizar diretivas que agilizam o seu dia a dia. O **TDS-vscode**, implementa as diretivas:

* `${command:AskForProgramName}`, solicitará o nome do programa a ser executado e seu uso é recomendado na propriedade `program`, quando o programa/função a ser executado variar a cada execução. Será mantido uma lista das execução para posterior seleção.
* `${command:AskForProgramArguments}`, solicitará a lista de parâmetros a serem repassados ao programa a ser executado e seu uso é recomendado na propriedade `programArguments`, quando os parâmetros variar a cada execução. Será mantido uma lista das execução para posterior seleção. Formatos da lista:
    1. _SmartClient_, precedidos da chave `-A`, p.e. `-a=10 -a="p1"`
    1. _TDS (eclipse)_, separados por espaços, p.e. `10 "p1"`
    1. _Função_, separados por vírgula, p.e. `(10,"p1")`

A lista de parâmetros poderá ser informada junto com o programa/função a ser executada e pode ser utilizado qualquer um dos formatos descritos na diretiva `${command:AskForProgramArguments}`.


