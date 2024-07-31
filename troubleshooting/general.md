# Resolução de problemas: gerais

São problemas que ocorrem desde a inicialização do **TDS VS Code** até a operação normal do dia-a-dia como compilar, gerar e aplicar pacotes de atualização (_patches)_ e outras, exceto ocorrências com  [Depuração](./debugger.md) e [TDS-Replay](./replay,md).

Veja também [Soluções de problemas](./troubleshooting.md).

## Acentuação e caracteres especiais nos códigos fontes

Tivemos notificações de problemas de codificação (_encode_) abrindo fontes antes salvos no _TDS (Eclipse)_, isso ocorre porque a codificão padrão VSCode é UTF-8 e o do **TDS-VSCode** é outro.
Para garantir a compilação é necessário compatibilizar a codificação da seguinte maneira:

> TODO: Revisar procedimentos

* No estado original o fonte será mostrado desta maneira:

  ![Encoding 1](https://raw.githubusercontent.com/totvs/tds-vscode/master/imagens/encoding/encoding1.png)

* Antes de editar/salvar qualquer fonte no **VS-Code** entre nas configurações (`Ctrl` + `Comma`).

* No campo de busca digite `totvsLanguageServer.filesystem.encoding` e selecione `Windows1252` ou `Windows1251`, se utilizar alfabeto cirílico.

* Abra o fonte com a nova _encode_ (reforçando que NÃO DEVE tê-lo salvo antes em UTF8)

  ![Encoding 3](https://raw.githubusercontent.com/totvs/tds-vscode/master/imagens/encoding/encoding3.png)

* Compile e/ou recompile o fonte e execute-o.

  ![Encoding 4](https://raw.githubusercontent.com/totvs/tds-vscode/master/imagens/encoding/encoding4.png)

Por padrão, o **TDS-VSCode** já vem configurado para usar a codificação `Windows1252 (cp1252)`.

## Erro na aplicação de pacotes de atualização (_patchs_) em servidores com versão 19.3.1.7 ou anterior

Temos notícias de problemas em aplicação de pacotes em _appServer_ com versão 19.3.1.7 ou anterior com SSL ligado (conexão segura).

_Solução_: Assim que possível, atualize o _appServer_.

_Paliativo_: Desative a comunicação segura (SSL).

## Pastas com acentuação

Houve  relatos onde o problema era relacionado com acentuações nas pastas do projeto/área de trabalho em uso.

 _Solução_: Remova quaisquer acentuações que existam no projeto/área de trabalho que estiver trabalhando.

## Capitalização em nomes de pastas e arquivos (_case_)

 No Windows a capitalização (_case_, maiúsculas e minúsculas) é irrelevante em de nomes de pasta e arquivos, mas em ambientes Linux e Mac[^1] podem ser. Devido ao uso de bibliotecas internas do **TOTVS Server**, nomes de pastas e arquivos são convertidos para minúsculas sempre, podendo causar problemas quando existem caracteres maiúsculos.

 _Solução_: Utilizar somente letras minúsculas em todo o caminho, inclusive no nome dos arquivos quando utilizar o **TDS VS Code** em Linux ou Mac. Veja também [Convenção para nomenclatura de _File System_ em ambiente _Linux_](https://tdn.totvs.com/x/h8BICw).

[^1]: O comportamento será determinado pelo sistema de arquivos (_file system_) utilizado ou pelo processo de montagem (_mount_).

## Falhas gerais na inicialização: commando `totvs-developer-studio.addServer` (ou outros) não encontrado

 Pode ocorrer tentar executar comandos do **TDS VS Code** sem uma pasta aberta (projeto/_workspace_).

 _Solução_: Sempre abra um projeto/_workspace_ ao utilizar o **TDS VS Code**.

## Erro ao adicionar servidores

Se durante a inicialização ocorrer um erro semelhante a:
`Activating extension 'TOTVS.tds-vscode' failed: Unexpected token , in JSON at position 18507`.

Ou tentar salvar uma nova definição de servidor ocorrer um erro semelhante a: `Unexpected token , in JSON at position 18507`.

É bem provável que o arquivo `servers.json` esta corrompido na sua estrutura.

 _Solução_: Verifique se consegue identificar o problema no arquivo `servers.json` utilizando um editor de textos simples ou especializado em JSON. Normalmente é apenas a falta ou sobra de uma vírgula que causa o problema. Se não encontrar o problema no arquivo JSON, você poderá apagar este arquivo, porém terá que registrar os servidores novamente.

## Compilação de fontes

 Os problemas mais frequentes que causam falha na compilação estão associadas a configuração de _includes_.

 _Solução_: Verifique as configurações de _includes_ no arquivo `servers.json` que se encontra na pasta `.totvsls` em sua pasta de usuário. Os _includes_ podem ser definidos por servidores (na sessão `configurations`) e na raiz na propriedade `_includes_`. Se não estiver definido no servidor, será utilizado o definido raiz, também chamado de _Global Include_. Os _includes_ devem ser os diretórios onde os arquivos `.ch` estão localizados. Veja também [Configuração de _Includes_](includes/includes.md).

> Os erros ocorridos durante a compilação de um fonte devem aparecer na visão `Problems` do **TDS VS Code** ou exibidos na visão `Output - TOTVS`.

## _Duplicated function_

 Se durante a compilação de um fonte, por exemplo `XPTO.PRW`, ocorrer o erro "_Duplicated function U_XPTO (found in XPTO(1).PRW)_", significa que a função já existe no RPO em outro fonte.

 _Solução 1_: Renomeie a função se for uma função nova.

 _Solução 2_: Remover do RPO a função já existente, criando um arquivo, neste exemplo o `XPTO(1).PRW` e acionar [Delete file/resource from RPO](rpo/maintenance.md#delete-file) para remover este arquivo e compile o `XPTO.PRW`.

>![CAUTION]
> Todas as funções definidas no fonte removido do RPO serão removidas. Não só a que foi acusada como duplicada.

## _File extension not in the allowed extensions list_

Ou _[SKIPPED] File extension for <file.ext> is not in the allowed extensions list_.

 Por padrão, somente serão compilados os fontes/recursos cujas extensões estiverem na lista de extensões permitidas configurada.

_Solução_: Se realmente for necessário a compilação desse arquivo, adicione a sua extensão na configuração `totvsLanguageServer.folder.extensionsAllowed` ou desabilite a aplicação do filtro em `totvsLanguageServer.folder.enableExtensionsFilter`

> ![TIP]
> Faça a habilitação com cautela, pois podem ser enviados para compilação arquivos indesejados ou que apenas iram inchar o RPO.

Saiba mais em [Configuração da extensão](configuration.md).

## Falha de conexão (_Retrieve connection error_)

Se ocorrer um erro semelhante  a:
`Retrieve connection error: Connection is not authenticated but requires authentication`
Indica que o _token_ de reconexão pode conter dados incorretos.

 _Solução 1_: Desconecte-se o servidor corrente e conecte-se novamente.

 _Solução 2_: Localize a configuração `totvsLanguageServer.reconnectLastServer` e desabilite temporariamente.

## Falha ao compilar, gerar/aplicar _patches_ (**TOTVS Server** Lobo Guará 19)

 A operação falha com uma mensagem semelhante a:
  `[FATAL] Aborting: the user must be logged in before xxxxx.`
 Certifique-se de que seu TOTVS Server está atualizado, pois se for uma versão RC (Release Candidate), do tipo `Build Version: 19.3.0.1_RC13`, é possível que esteja com um problema que foi corrigido no _TOTVS Server_.

 _Solução_: Atualizar o servidor Protheus com a versão mais recente.

## Usuário com acentuação no nome

 Se o seu usuário Protheus contém caracteres acentuados e/ou especiais, podem ocorrer erros de autenticação no ambiente.

 _Solução_: Use um nome de usuário que não contenha nenhum tipo de acentuação e/ou caracteres especiais.

>![NOTE]
> Essa ocorrência depende de como o servidor Protheus valida o usuário e como este esta configuração.

## Windows Server

Erro na instalação (ou uso) do **TDS VS Code** em _S.O._ do tipo _Windows Server_.

 _Solução_: Usar um _S.O._ homologado para o **VS-Code**.
Veja [Requirements](https://code.visualstudio.com/docs/supporting/requirements).

## Apresenta erro `C2090 File not found \<file>.ch`, porém a compilação ocorre sem problemas

A funcionalidade `Linter`, utiliza a pasta de definições global para resolução dos arquivos de definição (_#include_).

_Solução 1_: Configurar (ou revisar) a pasta de definições [global](servers.md#estrutura-do-arquivo-serversjson).

_Solução 2_: Desativar o [Linter](docs/linter.md)

## _Linter_ encontra-se ativado, porém aparenta não funcionar (versão 1.3.4 ou superior)

A funcionalidade `Linter`, utiliza a pasta de definições global para resolução dos arquivos de definição (_#include_).

_Solução 1_: Configurar (ou revisar) a pasta de definições [global](servers.md#estrutura-do-arquivo-serversjson).

_Solução 2_: Desativar o [Linter](docs/linter.md).
