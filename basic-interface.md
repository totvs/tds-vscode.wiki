# Básico Sobre a Interface do **TDS-VSCode**

Acione o ícone da TOTVS na barra de atividades (a esquerda da tela). Isso lhe dará acesso ao gerenciamento de servidores.

![Interface Extensão](./images/interface-1.png)

- A: Apresenta a visão `TOTVS: Servidores`
- B: Lista de servidores registrados
- C: Ações mais comuns
- D: Tela específica
- E: Ações da página
- F: Console de saída TOTVS

Na barra de _status_:

- F: Servidor corrente
  - Ao passar o _mouse_ sobre ele, lhe é apresentado informações sobre a conexão.
  - Se acionar o _mouse_ sobre ele, lhe é permitido a troca do servidor/ambiente.
- G: Situação do _token_ de RPO
  - Ao passar o _mouse_ sobre ele, lhe é apresentado informações sobre o _token_.
  - Se acionar o _mouse_ sobre ele, lhe é permitido informar, remover ou desabilitar o uso do _token_..

## Visão `TOTVS: Servidores`

Essa visão permite gerenciar os servidores com os quais trabalha. Veja também [Visão `TOTVS: Servidores`](./servers.md).

## Console de saída TOTVS

Todas as mensagens emitidas pela extensão, são exibidas na visão `Output` (console de saída) e seleção `TOTVS LS`. Se não estiver visível, ativar através do menu `View | Output` (atalho `Ctrl` + `Shift` + `U`) e selecione a opção `TOTVS LS` na lista de seleção da visão (canto direito da visão).

## Notificações

Além do console de saída, notificações são emitidas com as principais ocorrências através de um _popup_ no canto inferior direito, também chamada de "notificação _toast_".

Você pode configurar quais as mensagens serão exibidas caso ache a quantidade de notificações excessiva ajustando a propriedade `totvsLanguageServer.editor.show.notification`. Veja também [Configurações](./settings.md#edição).

## Telas Específicas

Algumas ações podem abrir uma tela específica para serem executadas ou com resultados da solicitação.

### Tela Simples

Cada campo (ou atributo) é composto por um identificador (etiqueta) e uma caixa para entrada/apresentação de dados. No final da caixa de dados, poderá haver um ícone, que ao passar o _mouse_ sobre ele, lhe apresentará informações (ícone cinza), motivo do erro (ícone vermelho) ou um aviso (ícone amarelo).
Os campos obrigatórios são indicados por um asterisco vermelho ao lado da etiqueta.

![Detalhe Campo](./images/interface-2.png)

Na base dessas telas, do lado direito, haverá uma ou mais ações, podendo ou não estar disponíveis de acordo com regras estabelecidas. Do lado esquerdo, há uma área de mensagens informativas/complementares.

![Detalhe Ações](./images/interface-3.png)

### Tela com Matriz de Dados

Algumas telas apresentam seus dados em forma de matriz.

![Detalhe Matriz](./images/interface-4.png)

- A: Filtro rápido: Ao inciar a digitação, o termo será aplicado como filtro, buscando em todas as células, aquela que contém o termo e apresenta somente as linhas que as contém.
- B: Filtro por campo: Ao ser acionado, apresenta uma caixa de entrada de dados por coluna. O termo informado nessa caixa, será aplicado somente nas células dessa coluna.
- C: Filtros pré-definidos: Ao ser acionado, aplicará filtros já determinados.
- D: Títulos de colunas: Apresenta um identificador para coluna. Algumas colunas podem ter ícones de ações:
  - Ordenamento: setas indicam a direção (ascendente ou descendente) da ordem sendo aplicada ou dois pequenos retângulos, que indicam que pode ser usada para ordenamento, mas não está ativo. Cada acionamento sobre esses ícones, alterna o comportamento.
  - Agrupamento: O ícone que parece uma lista com itens, indica que a coluna pode ser agrupada. Ao acionar, esta é removida da matriz e aparece uma barra na parte superior, com os valores dessa coluna para ser aplicado como filtro rápido.
- E: Barra de navegação: Permite navegar entre as páginas de dados. Na sequência temos:
  - Elementos por página
  - Primeira página
  - Volta 10 páginas
  - Volta uma página
  - Faixa de elementos visíveis
  - Total de elementos
  - Caixa para seleção de página
  - Total de páginas
  - Avança uma página
  - Avança 10 páginas
  - Última página
  