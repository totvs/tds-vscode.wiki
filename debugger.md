# TDS: Depuração e execução

Permite ao desenvolvedor executar e depurar programas AdvPL e Logix, agilizando o processo de detecção e correção de erros.

## Requisitos

- Servidor/ambiente conectado
- Executor configurado

> Recomenda-se que pastas e arquivos não contenham caracteres especiais e/ou acentuados e sempre em minúsculas de forma a manter a compatibilidade entre os diversos sistemas operacionais suportados pelo **TDS-VSCode** e seus componentes.
> Leia [Convenção para nomenclatura de File System em ambiente Linux](https://tdn.totvs.com/x/h8BICw).

## Recomendações

> - **NUNCA** faça depuração em ambiente de produção.
> - **NÃO** utilize os módulos *SIGAMDI* e *SIGAADV* para realizar uma depuração, utilize diretamente os módulos.
> - Não use _appServers_ compartilhado com terceiros, mesmo que ambientes distintos.
> - Prefira sempre um ambiente local para depuração.
> - **Clientes TCloud**: Os ambientes que estão no _TCloud_ em produção são _bloqueados_, por padrão, para depuração.
>   Solicite a promoão deste  _RPO_ para `DEV` e use esse ambiente, e se necessário, promova-o de volta para produção.
>   Para detalhes, entre em contato com o suporte do _TCloud_.

## Por quê não depurar em ambientes de "produção" ou compartilhados?

O processo de depuração, é composto de várias partes que se comunicam entre si e muitas vezes, aguardando ações dos usuários (continua, próximo passo e outras).

Quando estamos em uma depuração, pode ocorrer do **VS-Code** solicitar uma informação ao _appServer_ e este "congela" todas as _threads_ (conexões/usuários) para atender essa solicitação. Essa "congelada" pode levar até um ou mesmo dois segundos e isso acontece toda vez que o usuário que esta depurando, precisa tomar uma ação (continua, próximo passo e outras) e isso pode ser sentido por todos os usuários. Além disso o próprio usuário que esta depurando, pode receber informações de cada um dos usuários conectados ou _threads_ em execução, gerando uma troca constante de programas fontes ou informações irrelevantes naquele momento.

O _appServer_ também envia para o **VS-Code** algumas informações, tais como, "olha estou nesse fonte e nessa linha" e pergunta "O quê quer que eu faça?". Nesse ponto, pode ser necessário que o usuário em processo de depuração, responda com acionamento de uma ação, por exemplo, "vá para a próxima instrução" ou "execute esta função até terminar". Enquanto o _appServer_ aguarda a resposta, TODAS as _threads_ e conexões, ficam congeladas. E você foi no banheiro naquele momento. Dentro de alguns minutos terá um enxurrada de reclamações que o servidor travou.

Isso pode acontecer se tiver um, dez, cem, mil usuários. Imagina o problema. Cresce exponencialmente ao número de usuários.

Outra razão, é que devido ao processo de depuração do _appServer_, é necessário que o processo de depuração seja o primeiro a ser inicializados, pois somente as _threads_ iniciadas após eles que serão passíveis de depuração e para garantir isso, é comum encerrar na "força bruta" todas as _threads_ no ar, principalmente se a depuração for em _jobs_, _schedulers_, _rest_, e outros do tipo.

Espero ter esclarecido porquê não deve usar ambiente "produção" ou compartilhado em processos de depuração.

## Configuração de Executores

> Leia [Debugging](https://code.visualstudio.com/docs/editor/debugging), para conhecer o básico de depuração no **VS-Code**.

Se for utilizar o **SmartClient Desktop** no processo de depuração, é necessário que o sistema operacional onde o **TDS-Vscode** está sendo executado, esteja na lista de plataformas homologadas paro o **SmartClient Desktop** conforme [Sistemas operacionais homologados - SmartClient](https://tdn.totvs.com/display/tec/SmartClient+-+Sistemas+operacionais).

Se for depurar via _WebApp_, é necessário que o navegador web a ser utilizado seja homologado. Verifique em [Navegadores homologados](https://tdn.totvs.com/display/tec/SmartClient+HTML+%28WebApp%29+-+Navegadores+homologados), se o seu esta homologado.

### Criando um Executor com Assistente

Acione o atalho `Ctrl` + `Shift` + `P` e execute `TOTVS: Configure Launchers` que lhe apresentará um assistente de configuração de executores que permite criar uma nova configuração ou editar uma já existente. Preencha as informações solicitadas e acione `Save`.

![New Launcher SmartClient](./images/create-launcher-sc.png)

![New Launcher WebApp](./images/create-launcher-webapp.png)

> Observação: A seleção do `Smartclient` no MacOS não é suportada. Veja em [Smartclient MacOS](#sc-macos) como configurar manualmente um executor *Smartclient* para o MacOS.

### Criando um Executor Manualmente

A definição de executores encontra-se no arquivo `.vscode/launch.json` que, normalmente, é criado através na abertura da página de `Boas Vindas`. Caso isso não ocorra (devido a configurações do seu ambiente), você pode criá-lo manualmente executando:

- Na barra de atividades, acione a visão`Debug`
- Na barra de ferramentas (parte superior) da visão de `Debug`, abra a lista de seleção e acione `Add Configuration...`.
- Comece a digitar `TOTVS` e selecione o tipo desejado
    - _totvs_language_debug_, para usar _SmartClient Desktop_ (padrão)
    - _totvs_language_web_debug_, para usar _WebApp_
    ![Type Debugger](./images/select-type-debugger.png)
- Preencha os atributos solicitados conforme seu ambiente
- Salve o arquivo

## Exemplos de configuração

### TOTVS Language Debug (padrão)

```JSON
{
  "version": "0.2.0",
  "configurations": [
    {
    "type": "totvs_language_debug",
    "request": "launch",
    "name": "TOTVS Language Debug",
    "program": "${command:AskForProgramName}",
    "cwb": "${workspaceFolder}",
    "smartclientBin": "c:/totvs12/bin/smartclient/smartclient.exe",
    "isMultiSession": true,
    "enableTableSync": true
    }
  ]
}
```

### TOTVS Language Web Debug (_WebApp_)

```JSON
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "totvs_language_web_debug",
      "request": "launch",
      "name": "TOTVS Language Debug",
      "program": "${command:AskForProgramName}",
      "cwb": "${workspaceFolder}",
      "smartclientUrl": "http://localhost:8080",
      "isMultiSession": true,
      "enableTableSync": true
    }
  ]
}
```

No caso de efetuar uma depuração via `WebApp`, é necessário informar qual o navegador web será utilizado. Configure o caminho completo do navegador web através da propriedade `totvsLanguageServer.web.navigator`. Veja detalhes em [Configurações](./settings.md#depuração-e-execução).

Caso queira modificar o comportamento do navegador no momento da sua inicialização, você pode informar uma lista de argumentos que serão passados para o navegador via linha de comandos. Por exemplo, para forçar a abertura de uma nova janela no `FireFox`, informe na propriedade `totvsLanguageServer.web.arguments` o valor `["-new-window"]`. Para maiores detalhes sobre opções do navegador, consulte a documentação[^1] dele e sobre a propriedade `totvsLanguageServer.web.navigator`, veja detalhes [Configurações](./settings.md#depuração-e-execução). 


[^1]: Argumentos de linha de comando. Acessado em Maio/2024.

| Navegador |
| --------- |
| [Firefox](https://wiki.mozilla.org/Firefox/CommandLineOptions) |
| [Chromium](https://www.chromium.org/developers/how-tos/run-chromium-with-flags/) |
| [Edge](https://textslashplain.com/2022/01/05/edge-command-line-arguments/) Não oficial |

> Devido a uma limitação na execução do navegador **Safari** por linha de comando, este navegador não suportada a confifuração de argumentos para execução.

## SmartClient MacOS<a name="sc-macos"></a>

A configuração do parâmetro `smartclientBin` para o MacOS deve seguir o exemplo a seguir.

![SmartclientBin MacOS](./images/macos-smartclient.png)

## <a name="variable"></a>Variáveis de substituição

Veja [Variable substitution](https://code.visualstudio.com/docs/editor/debugging#_variable-substitution), para saber como funciona e as possibilidades de uso.

Os executores do **TDS-VSCode**, além da variáveis de substituição padrão do **VS-Code**, permite o uso de:

| Variável                       | Uso/Função                               |
| ------------------------------ | ---------------------------------------- |
| `${command:AskForProgramName}` | Solicita qual o programa a ser executado. |
| `${command:AskForProgramArguments}` | Solicita a lista de argumentos do programa a ser executado. |

O uso dessas variáveis, é recomendado para que o usuário possa escolher qual o programa a ser executado, e se necessário, quais os argumentos. Facilitando a depuração de múltiplos programas/cenários com apenas um executor.

A passagem de parâmetros equivale a usar o argumento `-a` do `SmartClient`. Tendo como exemplo a função abaixo, veja as opções de como informar a função no momento que for solicitado.

```ADVPL
user function u_myFunc(p1, p2, p3)
  // processamento conforme parâmetros
  ...
return
```

| Exemplos              | Parâmetros                     |
| --------------------- | ------------------------------ |
| `u_myFunc`            | `p1`=nil, `p2`=nil, `p3`=nil   |
| `u_myFunc()`          | `p1`=nil, `p2`=nil, `p3`=nil   |
| `u_myFunc("A")`       | `p1`="A", `p2`=nil, `p3`=nil   |
| `u_myFunc("A",,3)`    | `p1`="A", `p2`="", `p3`="3"    |
| `u_myFunc("A",.t.,3)` | `p1`="A", `p2`=".t.", `p3`="3" |

## Execução

Acione a visão `Debug` (`Ctrl` + `Shift` + `D`) e selecione o executor desejado na lista suspensa (topo da visão, ao lado do ícone semehante a uma seta).

Acione menu `Run`, `Start Without Debugging` (atalho `Ctrl` + `F5`) para iniciar a execução e informe o nome da função/programa a ser executado, se solicitado. Veja [Variáveis de substituição](#variable).

## Depuração

> Recomenda-se a leitura de [Debugging Actions](https://code.visualstudio.com/docs/editor/debugging#_debug-actions).

Acione a visão `Debug` (`Ctrl` + `Shift` + `D`) e selecione o executor desejado na lista suspensa (topo da visão, ao lado do ícone semehante a uma seta).

Acione menu `Run`, `Start Debugging` (atalho `F5`) para iniciar a depuração e informe o nome da função/programa a ser executada, se solicitado.  Veja [Variáveis de substituição](#variable).

![Start Debug](./images/start-debug.gif)

É possível verificar valores de variáveis, conteúdo de tabelas e executar métodos/funções durante o processo de depuração.

Coloque um ponto de parada onde achar necessário. Veja [Debugging Breakpoints](https://code.visualstudio.com/docs/editor/debugging#_breakpoints) e ao ser atingido, pode verificar valores de variáveis ou observar (_watch_), pilha de chamada e outras informações nas visões a esquerda da tela.

Na visão `Watch`, é possível adicionar variáveis (ou operações) para observação acionando o ícone semelhante ao sinal soma ou passando o ponteiiro do _mouse_ sobre a variável que esta no fonte.

Para observar uma tabela, digite `table:alias_da_tabela`, por exemplo `table:SM0`.

Também pode informar operações ou funções, por exemplo: `nQtde * nVlUnit * 0.3` ou `substr(cDesc,1,10)`.

### Usando Console de Depuração

> Veja [Debug Console REPL](https://code.visualstudio.com/docs/editor/debugging#_debug-console-repl).

![Debug Console](./images/debug-console.gif)

### Sincronismo de Tabelas Durante a Depuração

![Debug Table Sync](./images/table-sync-showing-tables.gif)

O sincronismo de tabelas pode ser alterado por configuração no executor antes de iniciar a depuração, usando a chave `enableTableSync`. Por padrão, vem habilitado.

![Debug Table Sync](./images/table-sync-enable-table-sync-property.gif)

Também é possível alterar essa opção durante o processo de depuração acionando o atalho `Ctrl` + `Shift` + `P`, `TOTVS: Toggle table sync`. Note que ao usar esse comando, o parâmetro do executor é alterado, portanto na próxima depuração irá utilizar essa definição.

![Debug Table Sync](./images/table-sync-command-toggle-table-sync.gif)

<!-- ![Debug Table Sync](./images/table-sync-command-toggle-changing-property.gif)
 -->

![Debug Table Sync](./images/table-sync-debug-commands.gif)

## Depuração _Webapp_

Ao iniciarmos uma depuração através de uma configuração `totvs_language_web_debug` o processo é praticamente o mesmo de uma depuração normal.

A diferença será que ao invés de abrir o **SmartClient Desktop**, será aberta a URL do _WebApp_ configurado no executor no navegador configurado em `totvsLanguageServer.web.navigator`. Veja detalhes em [Configurações](./settings.md#depuração-e-execução).

![Debug HTML](./images/debug-html.gif)

O restante do processo é o mesmo do _SmartClient Desktop_.

## Depuração de Serviços (_jobs_)

> A principal característica de um serviço, é que a sua execução não esta diretamente relacionada a interface com o usuário (_SmartClient_ ou _WebApp_) e normalmente, é executado em segundo plano pelo _appServer_.

### Preparação para Serviços REST

1. No arquivo de configuração do _appServer_ (`ini`), comente a sessão `[OnStart]`.
1. Ainda no arquivo de configuração do _appServer_, na sessão `[General]`, ajuste a chave `BUILDKILLUSERS=1`.
1. Reinicie a execução do _appServer_.
1. Abra o arquivo `.vscode\launch.json`.
1. Localize a definição de executor que será utilizada e adicione a chave `enableMultiThread: true`.
1. Crie um arquivo-fonte e adicione o código abaixo, adequando-o se necessário.

```ADVPL
user function startRest()
  //O nome do job REST e ambiente de execução dele, podem ser obtidos no arquivo
  //de configuração do _appServer_.
  //Detalhes da função em https://tdn.totvs.com/display/tec/StartJob
  startjob("HTTP_START", "p12", .f.) //lwait, sempre dever ser false
  sleep(15000) //aguarda o serviço ser inicializado. Ajuste o tempo se necessário.
  alert(">> Serviço REST inicializado. <<")
return
```

Veja [Execução-da Depuração](#execução-da-depuração) para iniciar a depuração.

### Preparação para Outros Serviços

1. No arquivo de configuração do _appServer_ (`ini`), na sessão `[OnStart]` deixe ativo somente os serviços necessários na depuração e na chave `RefreshRate`, informe o intervalo de `60` segundos. Ajuste para mais ou menos tempo se necessário.
1. Ainda no arquivo de configuração do _appServer_, na sessão `[General]`, ajuste a chave `BUILDKILLUSERS=1`.
1. Reinicie a execução do _appServer_.
1. Abra o arquivo `.vscode\launch.json`.
1. Localize a definição de executor que será utilizada e adicione a chave `"enableMultiThread": true`;

Veja [Execução-da Depuração](#execução-da-depuração) para iniciar a depuração.

### Execução da Depuração

1. Encerre todos os serviços e conexões.
   _**Dica**: Compilar qualquer fonte, encerra todos os serviços e conexões existentes._
1. Coloque um ponto de parada que será executado quando o serviço for requisitado.
1. Iniciar a depuração executando qualquer função do _RPO_ para que mantenha uma conxão do depurador com o _appServer_.
   Se serviço _REST_, execute a função `u_startRest` e aguarde a mensagem de serviço inicializado.
1. Acione o serviço por fora do **VS-CODE**, por exemplo executando o `SmartClient` ou `WebApp` ou mesmo uma requisição (http, rest, etc) usando aplicativos de terceiros apropriados.
1. Quando a depuração parar no ponto de parada, prossiga com a depuração normalmente.

## Depuração de PO UI

Existe uma particularidade encontrada nas rotinas de *PO UI*, que elas rodam em um processo diferente do executado inicialmente, então ao depurar essas rotinas, precisamos habilitar a depuração de mpultiplas *thread*.

1. Abra o arquivo `.vscode\launch.json`.
1. Localize a definição de executor que será utilizado e adicione a chave `enableMultiThread: true`.
1. Quando a depuração parar no ponto de parada, prossiga com a depuração normalmente.

## Funcionalidades Estendidas de Depuração

Por padrão, as funcionalidades estendidas estão desligadas. Para ligá-las, adicionar na configuração do lançador de depuração a chave `extendFeatures`, ligando as funcionalidades que deseja ativar.

Algo semelhante a:

```json
{
	"version": "0.2.0",
	"configurations": [
		{
			"type": "totvs_language_debug",
			"request": "launch",
      ...
      "extendFeatures": {
				"charDetails": true
			}
		}
	],
...
}
```

### Funcionalidade Estendida: `charDetails`

Quando desligada (padrão) a depuração de tipos `char` (_string_), não apresenta alteração e se ativada, passa a apresentar detalhes sobre a variável/campo, mudando a forma de visualização.

| Desligada | Ligada |
| --------- | ------ |
| ![CharDetails desligada](./images/char-details-false.png) | ![CharDetails ligada](./images/char-details-true.png) |

Variáveis do tipo _string_ (_character_), podem conter dados nos formatos CP1252/CP1251 ou UTF8, que podem ser diferenciadas pelo prefixo `UTF8` em seus valores nas visões `Variables`, `Watches` e `REPL` ou ao passar o _mouse_ sobre a variável.

![Variables](./images/debugger-variables.png)

Na imagem acima, `cString` esta com conteúdo CP1252 (padrão AdvPL) e `cString2`, o conteúdo é UTF8.
Ao expandir a `cString2`, você obterá mais detalhes.

![Variables: expanded](./images/debugger-variables-expanded.png)

Onde:

| | |
| - | - |
| ``Raw`` | É o dado bruto (como armazenado na memória do Protheus). |
| ``Length`` | É o tamanho da _string_ do dado bruto. |
| ``<variável> (ASCII)``   | Sequencia _byte_ a _byte_ da _string,_ apresentando o caractere ASCII, seu código em hexadecimal e seu código decimal. |

Ao utilizar o _console de debug (REPL)_ para entrada de expressões, esta será tratada para apresentar da mesma forma. Lembre-se que o padrão é CP1252/CP1251.

![REPL](./images/debug-repl1.png)
![REPL](./images/debug-repl2.png)

Caso queira informar conteúdo em UTF-8, deverá usar a função ``encodeUTF8``.

![REPL](./images/debug-repl3.png)

Ao comparar variáveis com conteúdo em formato diferente, sempre resultará em ``.F.`` (veja a sequencia de _bytes_).

![REPL](./images/debug-repl4.png)

Outras operações com _strings_ podem apresentar comportamento diferente se o conteúdo for UTF8.

![REPL](./images/debug-repl5.png)
