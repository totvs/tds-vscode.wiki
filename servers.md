# Visão `TOTVS: Servers`

Permitir gerenciar os servidores com os quais trabalha. Por padrão, a lista de servidores é armazenado na pasta do usuário, sub-pasta `.totvsls`. Os servidores aqui resgistrados ficam disponíveis para todas as áreas de trabalho. 

Você pode definir uma lista de servidores por área de trabalho, ajustando [Local de gravação de servers.json](#local-de-gravação-de-serversjson).

- Visão `TOTVS: Server`,  acione o ícone da TOTVS na barra de atividades, a esquerda da tela.

## Registro de Servidores

- Acionar o ícone semelhante ao sinal de soma, no canto superior direito da visão, ao lado da aba `Servidores`.
- Preencher as informações solicitadas.
- Acionar o  botão `Salvar`.

Veja também: [TOTVS: Adicionar Servidor](./commands/add-server.md)

## Conexão com Servidores

- Acionar o menu de contexto no servidor desejado e acionar `Connect` ou o ícone semelhante a dois conectores.
- Informar `ambiente`, `usuário (Protheus)` e `senha`  para prosseguir.
- Aguardar o término da conexão.

Veja também: [TOTVS: Conectar Servidor](./commands/connect-server.md)

## Renomear Servidores

- Acione o menu de contexto no servidor desejado e acionar `Rename`.
- Informe o novo nome.
- Confirmar a operação.

Veja também: [TOTVS: Renomear Servidor](./commands/rename-server.md)

## Edição de Servidores

- Acione o menu de contexto no servidor desejado e acionar `Edit` ou o ícone semelhante a um lápis.
- Preencher as informações solicitadas.
- Acionar o  botão `Salvar`.

Veja também: [TOTVS: Editar Servidores](./commands/edit-server.md)

## Remoção de Servidores

- Acione o menu de contexto no servidor desejado e acionar `Delete` ou o ícone semelhante a uma lata de lixo.
- Confirmar a ação.

Veja também: [TOTVS: Remover Servidores](./commands/delete-server.md)

## Configurações das Definições

As configurações com os registros dos servidores podem ser editados manualmente, desde que com cuidado e *nenhum* servidor conectado/selecionado, via editor de texto. Acionar o ícone semelhante a uma engrenagem, no topo da visão.

> [!ALERT] 
> A edição deve ser efetuada com *nenhum* servidor conectado.
> Faça um cópia de segurança antes. Modificações erradas podem inviabilizar seu uso ou mesmo da extensão.

## Estrutura do arquivo `servers.json`

Exemplo de um arquivo `servers.json`.

```json
{
  "version": "0.3.0",
  "includes": [
    "m:\\protheus\\includes",
    "m:\\protheus\\includes_tlpp"
  ], 
  "permissions": {
    "authorizationtoken": ""
  },
  "configurations": [
    {
      "id": "pgfb077eunhkt1u2mu4794eqxtfvj",
      "type": "totvs_server_protheus",
      "name": "p20",
      "port": 2030,
      "address": "localhost",
      "buildVersion": "7.00.210324P",
      "secure": true,
      "includes": [],
      "environments": ["p12"],
      "username": "admin",
      "environment": "p12",
      "token": "djM6cGdmYjA3N2..."
    }
  ],
  "savedTokens": [
    [
      ...
    ],
    [
      ...
    ],
  ],
  "lastConnectedServer": "pgfb077eunhkt1u2mu4794eqxtfvj"
}
```

| Chave                 | Descrição/uso                                                                           |
| --------------------- | --------------------------------------------------------------------------------------- |
| `version`[^1]             | Versão do arquivo. Não editar.                                                          |
| `includes`           | Lista de pastas global para busca de arquivos de definição. |
|                       | Utilizada quando não informada na definição do servidor e para o [linter](docs/linter). |
| `permissions`        | Lista de permissões.                                                                    |
| `authorizationtoken`  | Chave de compilação com as permissões.[^2]                                                  |
| `configurations`     | Configurações de servidores registrados para uso. |
| `id`                 | Identificação única, gerada no momento de seu registro.                                 |
| `type`               | Tipo do servidor, pode ser:                                                            |
|                       | - `totvs_server_protheus`, para servidores com suporte a Adv/PL. (versão ).                        
|                       | - `totvs_server_logix`, para servidores com suporte a Adv/PL e 4GL.                     |
|                       | - `totvs_server_totvstec`, para servidores com suporte a Adv/PL e 4GL, versão iqual ao superior 7.00.210324P (**Harpia**) .                     |
| `name`               | Identificação do servidor para humanos.                                                 |
| `port`               | Porta de conexão.                                                                       |
| `address`            | Endereço IP ou nome da estação do servidor.                                             |
| `buildVersion`       | Versão do servidor.[^3] |
| `secure`             | Conexão segura (SSL) ou não. [^3] |
| `includes`           | Lista de pastas para busca de arquivos de definição. Se omitido, utilizará a lista padrão.                                              |
| `environments`       | Ambientes acessados.                                                                    |
| `username`           | Último usuário utilizado na conexão.                                                    |
| `environment`        | Último ambiente utilizado na conexão.                                                   |
| `token`              | Código de acesso para reconexão. Valor obtido automaticamente.                          |
| `savedTokens`[^1]        | Listas de código de acesso, associados a um servidor e ambientes.                       |
| `rpoToken`[^1] | Informações sobre *token* de *RPO*. |

[^1]: Não editar.
[^2]: Necessário somente para desenvoledores internos. Veja também [Manutenção de RPO](./rpo.md#token-de-rpo).
[^3]: Valor obtido automaticamente. Se houver problemas de conexão, remova-o para que este seja obtido novamente.

## Local de gravação de *servers.json*

Por padrão, o arquivo com os registros de servidores é armazenado no arquivo `servers.json`, na área do usuário conforme o sistema operacional.

| S.O. | Pasta |
| ---- | ----- |
| Windows* |  `%USERPROFILE%\.totvsls\settings.json` |
| MacOS |`$HOME/.totvsls/settings.json` |
| Linux | `$HOME/.totvsls/settings.json` |

Caso deseje ter o registro de servidores por área de trabalho, ajustar [`totvsLanguageServer.workspaceServerConfig`](./settings.md). Veja também [Configurações](settings.md).

![Workspace Server Config](./images/workspaceServerConfig.png)

Ou use a troca rápida disponível na barra de *status*.

![Workspace Server Config](./images/toggleSaveLocation.gif)

A troca rápida aplica-se somente a área de trabalho corrente e se sobrepõem a configuração por usuário. Detalhes em [User and Workspace Settings](https://code.visualstudio.com/docs/getstarted/settings).

## Sistema de Privilégios

O **TDS-VSCode** suporta um sistema simples de privilégios, através de  configuração efetuada no arquivo de configuração do **Protheus Server** (`appServer.ini`), podendo-se configurar privilégios para determinadas operações e estações, através da adição de chaves na sessão `[TDS]`.

> Quando a conexão é local (*localhost*), não há restrições (sessão `[TDS]` é ignorada).
>
> Modificações na sessão `[TDS]` requer **reconexão** do **VS-Code**.

> [!ALERT]
> Para manter o mesmo comportamento de ambientes com versões mais antigas, todas as operações vem liberadas por padrão na ausência da sessão `[TDS]` ou da chave da operação.

### Especificação da sessão

```ini
[TDS]
AllowApplyPatch=<IP/name list>
AllowBuildPatch=<IP/name list>
AllowMonitor=<IP/name list>
AllowCompile=<IP/name list>
EnableDisconnectUser=<IP/name list>
EnableSendMessage=<IP/name list>
EnableBlockNewConnection=<IP/name list>
EnableStopServer=<IP/name list>
```

`<IP/name list>`: Lista de estações com o privilégio liberado, identificada pelo seu endereço IP ou nome (*host name*) e separadas por vírgula.

| Chave                      | Permissão                                 |
| -------------------------- | ----------------------------------------- |
| `AllowApplyPatch`          | Aplicar pacotes de atualização (*patchs*) |
| `AllowBuildPatch`          | Gerar pacotes de atualização (*patchs*)   |
| `AllowCompile`             | Compilar fontes e recursos                |
| `AllowMonitor`             | Acesso ao monitor de conexões             |
| `EnableDisconnectUser`     | Desconectar usuários                      |
| `EnableSendMessage`        | Enviar mensagens                          |
| `EnableBlockNewConnection` | Bloquear novas conexões                   |
| `EnableStopServer`         | Encerrar o *appServer*                    |

> [!TIP]
> Para liberar o privilégio a qualquer estação, coloque `*` (valor padrão) e coloque `0` (zero), para bloquear.

### Exemplo

> Linhas com ponto-e-virgula indicam comentário.

```ini
[TDS]
; Somente a estação `PRODUCAO` ou IP `10.173.7.129` podem aplicar atualizações.
AllowApplyPatch=PRODUCAO, 10.173.7.129
; Ninguém pode gerar pacotes de atualização ou compilar.
AllowBuildPatch=0
AllowCompile=0
; Somente as estações `ADMIN_1`, `ADMIN_2` e `SUPER_ADMIN` podem monitorar conexões.
AllowMonitor=ADMIN_1, ADMIN_2, SUPER_ADMIN
; Todos que tenham privilégio de acesso ao monitor, podem desconectar usuários.
EnableDisconnectUser=*
EnableSendMessage=*
; Somente a estação `SUPER_ADMIN` pode bloquear novas conexões e parar o servidor.
EnableBlockNewConnection=SUPER_ADMIN
EnableStopServer=SUPER_ADMIN
```

Passando o ponteiro do *mouse* sobre a indicação de servidor/ambiente selecionado (barra de status), lhe será apresentado os privilégios que lhe foram concedidos.

![Privilégios](./images/my-privileges.png)
