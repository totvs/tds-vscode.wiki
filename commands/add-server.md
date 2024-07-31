# TOTVS: Adicionar Servidor

Permite adicionar ou editar informações de servidores Protheus, que serão utilizados no ciclo de desenvolvimento/depuração.

- Visão: `TOTVS: Servers`, ícone `+` no canto superior direito da visão ou menu de contexto da visão `Add Server`.

- Atalho: `Ctrl` + `Shift` + `P` e digite `TOTVS: Add Server`

## Requisitos

- Servidor Protheus em execução e acessível.

  O servidor deve ser _standalone_, ou seja, não pode estar em um contexto de balanceamento de carga ou _broker_.
  Nesses casos, deve-se utilizar um dos servidores identificados como _slave_.

> [!TIP]
> Faça um teste de conexão com o servidor, via _SmartClient_ ou _WebApp_, fora do **VS-Code** antes de registrá-lo.

## Como Adicionar Um Servidor

1. Acionar ação `Adicionar` (ícone `+`) no canto superior direito da visão ou pelo painel de comando (`Ctrl` + `Shift` + `P`, `TOTVS: Add Server`).
![Adicionar Servidor](./add-server.png)
1. Preencha as informações solicitadas.
1. Acionar o botão `Salvar`.

Após salvar a configuração do servidor, o mesmo será validado e estando correto e com a opção `Conectar Imediatamente` ativa, o processo de conexão terá inicio. Veja também [Conectar Servidor](./connect-server.md)

Uma vez registrado o servidor, além de conectar, você pode:

- [Editar](./edit-server.md)
- [Renomear](./rename-server.md)
- [Remover](./delete-server.md)
