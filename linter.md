# TDS: Linter

> Requisitos

- Projeto aberto
- Lista de [_Includes_ global](./commands/global-include.md) configurado

> Recomenda-se que pastas e arquivos não contenham caracteres especiais e/ou acentuados e sempre em minúsculas de forma a manter a compatibilidade entre os diversos sistemas operacionais suportados pelo **TDS-VSCode** e seus componentes.
> Leia [Convenção para nomenclatura de File System em ambiente Linux](https://tdn.totvs.com/x/h8BICw).

O _Linter_ é um analisador de código estático que aponta erros de programação em seu código durante a edição ou em segundo plano. Ele apresenta os problemas encontrados no próprio editor e também na visão de _Problemas_ (`Ctrl` + `Shift` + `M`).

![Linter](./images/linter.gif)

Este recurso ajudará o desenvolvedor a identificar problemas antes de efetuar a compilação no _AppServer_, auxiliando-o a eliminar avisos (_warnings_) e alguns erros, pois estes já serão identificados mesmo antes de sua compilação.

## Comportamento do _linter_

Por padrão, este vem ativado somente para aplicação em arquivos abertos. Para alterar o comportamento, ajuste a propriedade `totvsLanguageServer.editor.linter.behavior`. Veja [Settings](./settings.md).

![Comportamento do _linter_](./images/linter-settings.png)

## Includes

Como em qualquer compilação de um fonte AdvPL é necessário que o diretório de _Includes_ esteja configurado corretamente para que o processo funcione.

Caso ocorra o erro `C2090 File not found ...`, é provável que o diretório de _Includes_ não esteja configurado corretamente. Revise as configurações do servidor e _includes_ global.

> **Arquivos 4GL e PER (Logix):**
> Para a correta análise desses arquivos o _Linter_ necessita do arquivo `.SCH` (_Scheme_ do banco de dados, normalmente `logix.sch`). A busca por esse arquivo é feita na lista de _includes_ configurada.

## Marcações de Erros ou Avisos

As marcações de ocorrência de erros ou avisos, serão apresentadas no próprio Editor e também na visão `Problemas` (`Ctrl` + `Shift` + `M`) em tempo de edição.

Se for encontrado um erro no código ele será destacado com a cor vermelha (padrão) no editor e não indicará mais nenhum outro erro até que este seja sanado.

Caso contrário, lhe será apresentados avisos (_warnings_), se existirem.

> Recomenda-se que os mesmos sejam sanados. Isso ajudará a melhorar seu código, além de evitar que no futuro, estes avisos passem a ser erros.

Caso obtenha erros ou avisos que não fazem sentido, realize a compilação do fonte. Caso o erro ou aviso persista após a compilação, favor abrir um [chamado diretamente na TOTVS](https://totvscst.zendesk.com/hc/pt-br/#home) informando o problema encontrado na compilação, para que o time do _AppServer_ possa avaliar a questão. Quando o problema for solucionado pelo time de _AppServer_, o _Linter_ receberá a correção nas próximas atualizações da extensão.
