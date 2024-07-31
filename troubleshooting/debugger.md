# Resolução de problemas: depuração

São problemas que ocorrem especificamente durante a depuração de um programa. Veja também [Depuração](./debugger.md) e [TDS-Replay](./replay,md).

Veja também [Soluções de problemas](./troubleshooting.md).

## Pastas com acentuação

 Apesar de já descrita na seção de **"Problemas Gerais"** existem problemas que ocorrem ao adicionar um _Ponto de Parada_ em fontes cujos caminhos contem acentuação em qualquer nível.

 _Solução_: Remova quaisquer acentuações que existam no projeto/_workspace_ que estiver trabalhando.

## Depuração não inicia

 Se a depuração não iniciar, verifique se o _Smartclient_ utilizado é o correto para a versão do _TOTVS Server_ utilizado e o tipo de depuração é `totvs_language_debug`.

 _Solução_: Execute o comando `Run` (`Ctrl` + `F5`) e veja se o SmartClient é executado corretamente. Se não executar, reveja as configurações de depuração (`launch.json`). Veja [Depuração](debugger.md)

## Valores de variáveis _string_ não aparecem corretamente

> TODO: Documentar string UTF-8
