# Resolução de problemas: depuração

São problemas que ocorrem especificamente durante a execução do **TDS-Replay**. Veja também [Gerais](./general.md) e [Depuração](./debugger.md).

Veja também [Soluções de problemas](./troubleshooting.md).

## Visão de `TimeLine` abre, mas a tabela não aparece, ficando apenas com uma tela preta

 O **VSCode** fez uma modificação interna a partir da versão 1.73 que teve impacto na abertura da tela de _TimeLine_ do **TDS Replay**.

 _Solução_: Atualize o plugin `tds_vscode` para a versão mais recente e acima da **v1.3.16-RC3**.

 _Paliativo_: Para funcionar com a versão 1.3.16-RC3 ou anterior do plugin tds_vscode, é necessário fazer o `downgrade` do **VSCode** para a versão [1.72](https://code.visualstudio.com/updates/v1_72).
