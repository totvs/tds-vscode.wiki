# TDS: Monitor

Permite monitorar a atividade do servidor e interagir com as sessões (_threads_), enviando mensagens a usuários, encerrando sessões e outras atividades.

# Requisitos

- Servidor/ambiente conectado
- Usuário autenticado (se requerido)

![Monitor View](./images/monitor.png)

|     | Descrição                                                     |
| --- | ------------------------------------------------------------- |
| A   | Identificação do servidor sendo monitorado e resumo dos dados |
| B   | Botoeira de ações                                           |
| C   | Cabeçalho                                                     |
| D   | Sessões                                                       |
| E   | Paginação                                                     |

Se acionar o _mouse_ sobre o cabeçalho de uma coluna, as sessões passam a ser ordenadas por ela. No primeiro acionamento os dados são ordenados em ordem crescente, no segundo em ordem decrescente e no terceiro a ordenação é cancelada.

A primeira coluna é para a seleção das sessões cuja ação será aplicada, podendo-se selecionar uma ou mais sessões.

![Monitor View](./images/monitor/monitor_1.gif)

Junto a identificação do servidor, você pode efetuar buscas cujo valor é aplicado em todas as colunas do tipo texto e a paginação permite navegar entre as páginas de dados e pode ser configurada o tamanho da página acionando a lista de opções (_combo_).

![Monitor View](./images/monitor/monitor_2.gif)

## Betoneira de ações

![Monitor View](./images/monitor/botoneira.png)

> As ações estão descritas na ordem da botoneira.

### Apresenta/esconde colunas

![Monitor View](./images/monitor/column.gif)

### Bloqueio/desbloqueio de novas conexões

![Monitor View](./images/monitor/lock.gif)

### Envio de mensagens

![Monitor View](./images/monitor/send-message.gif)

### Desconexão de sessões

![Monitor View](./images/monitor/disconnect.gif)

### Parar servidor

![Monitor View](./images/monitor/stop.gif)

### Agrupamento de dados

![Monitor View](./images/monitor/group.gif)

### Filtro por coluna

![Monitor View](./images/monitor/filter.gif)

### Frequência de atualização

![Monitor View](./images/monitor/speed.gif)

Ao configurar para `manual`, acione a ação `Refresh` quando desejar atualizar os dados.

## Redefinir

Restaura a configuração padrão do monitor.

![Monitor View](./images/monitor/reset.gif)

## Configuração de código de página por ambiente(#codepage)

Em determinados ambientes (_environments_), o código de página para dados pode não ser o padrão CP-1252. Nesse caso, é necessário que você configure a codificação correta, que pode ser obtida na chave [`StringCodePage`](https://tdn.totvs.com/display/tec/StringCodePage) no arquivo de configuração do servidor (_.ini_).

![Changing page code](./monitor/change_enconding.gif)