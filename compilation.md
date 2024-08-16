# TDS: Compilação

Efetua procedimentos de compilação e recompilação de arquivos fontes e de recursos.

## Requisitos

- Servidor/ambiente conectado
- Usuário autenticado (se requerido)
- Pastas para buscas de arquivos de definição (_includes_)
- Acesso exclusivo ao _RPO_
- Chave de compilação ou _token_ de RPO (apenas para _functions_ e _main functions_)

> Recomenda-se que pastas e arquivos não contenham caracteres especiais e/ou acentuados e sempre em minúsculas de forma a manter a compatibilidade entre os diversos sistemas operacionais suportados pelo **TDS-VSCode** e seus componentes.
> Leia [Convenção para nomenclatura de File System em ambiente Linux](https://tdn.totvs.com/x/h8BICw).
>
>
> **Drives de rede** ou em **nuvem**.
>
> **Não** se deve utilizar drives de rede compartilhados, mesmo mapeados, ou drives na nuvem (Google Drive, OneDrive, etc.), pois eles podem causar comportamentos adversos como a compilação parcial de um fonte, por exemplo.

## Sobre o uso de chaves e tokens de compilação

As chaves de compilação ou _tokens_ de compilação empregados na construção do **Protheus** e suas funcionalidades, são de uso restrito dos _desenvolvedores_ de cada módulo.

Em caso de mau uso destas chaves ou _tokens_, por qualquer *outra parte*, que não a referida acima, a mesma irá se responsabilizar, direta ou regressivamente, única e exclusivamente, por todos os prejuízos, perdas, danos, indenizações, multas, condenações judiciais, arbitrais e administrativas e quaisquer outras despesas relacionadas ao mau uso, causados tanto à **TOTVS** quanto a terceiros, eximindo a **TOTVS** de toda e qualquer responsabilidade.

## Compilando fonte do editor corrente

Para compilar o fonte do editor corrente, acione o atalho `Ctrl`  + `F9` (ou `Ctrl`  + `Shift`  + `F9`) ou `Ctrl`  + `Shift`  + `P` e execute o comando `TOTVS: Compile Selection`.

> A compilação acionada no editor, sempre irá recompilar o fonte.

## Compilando todos os fontes abertos

Para compilar todos os fontes abertos em edição, acione `Ctrl`  + `F10` ou `Ctrl`  + `Shift`  + `P` e execute o comando `TOTVS: Compile Open Editors`. Para recompilar, acione `Ctrl`  + `Shift`  + `F10`.

## Compilando arquivos não abertos para edição ou pastas

Na visão `  explorer`, selecione um ou mais arquivos (ou pastas), acionar o menu de contexto sobre a seleção e opção `Recompilar` ou `Ctrl`  + `F9`

> Para compilar, acionar o menu de contexto pressionando a tecla `Alt` ou `Ctrl`  + `Alt` + `F9`.

## Resultado da compilação

Após a compilação de múltiplos arquivos, existe a opção de abrir uma tabela com informações de todos os arquivos que foram compilados. Para exibir essa tabela, selecione mais de um arquivo, compile e após a compilação lhe será questionado a apresentação ou não.

![Show Compile Result](./images/askCompileResult.png)

Ao confirmar, uma tabela de resultados semelhante a abaixo será exibida, ordenada pela coluna de resultado.

O comportamento pode ser modificado através da propriedade `totvsLanguageServer.showCompileResult`no arquivo `settings.json`. Veja [Configurações](./settings.md#compilação).

> A propriedade `totvsLanguageServer.askCompileResult`  esta depreciada em favor de `totvsLanguageServer.showCompileResult`. Caso a mesma tenha sido definida o comportamento para `true`, será o mesmo que `Sim, sempre` e se `false`, será o mesmo que `Não, sempre`.

![TableCompileResult](./images/compileResults.png)

## Acesso Exclusivo ao _RPO_

Para compilar necessitamos de acesso exclusivo ao RPO. Caso contrário, o _Server_ retornará um erro de:

> It wasn't possible to obtain exclusive access to the objects repository

Nesse caso você precisará desconectar todos os usuário (inclusive _JOBS_) que estejam acessando o _RPO_.

Uma forma mais simples é configurar a chave [buildKillUser](https://centraldeatendimento.totvs.com/hc/pt-br/articles/360018481631-MP-ADVPL-ENCERRAR-TODAS-AS-CONEX%C3%95ES-QUANDO-SOLICITADO-UMA-COMPILA%C3%87%C3%83O-) no _server_ e ele fará a desconexão de todos os usuários (e _JOBS_) antes de efetuar a compilação.

## Configurações de Compilação

O processo de compilação pode ter o seu comportamento modificado através das [Configurações](./settings.md#compilação).

## Compilação de _Function_ e _Main Function_

Para compilar arquivos fontes que contenham _functions_ e/ou _main function_ você precisa ter uma chave chave de compilação ou _token_.

> A partir de **17/05/2019** todas as chaves devem ser regeradas utilizando o ID exibido neste assistente. Isso se faz necessário devido a inclusão do suporte de chave em em Linux e MAC, implementado nesta data.

![Compile Key](./images/compileKey.gif)

> A partir de **servidores 7.00.210324P (Harpia)**, as chaves de compilação devem ser substituídas pelo _token RPO_.

## Chave de Compilação

### Solicitação

Na visão de `TOTVS: Servers`, acione o menu de contexto e a opção `Compile Key` ou `Ctrl`  + `Shift`  + `P` e execute `TOTVS: Compile Key`. Lhe será apresentado o assistente para aplicação de chave. Enviar o ID da estação (_Machine ID_) para o responsável por geração de chaves (informe-se com o seu superior)

Ao receber o arquivo de autorização (`.aut`), retorne para este assistente e prossiga com a aplicação da chave.

### Aplicação

Na visão de `Servers`, acione o menu de contexto e a opção `Compile Key` ou `Ctrl`  + `Shift`  + `P`  e execute `TOTVS: Compile Key`. Lhe será apresentado o assistente para aplicação de chave. Selecione o arquivo de autorização (`*.aut`), acione `Validar` e em seguida `Salvar`.

> Pode remover a chave atual, acionando `Clean` e em seguida `Salvar`.

## _Token de RPO_ 

> Válido somente para desenvolvedores dos módulos.

Veja detalhes em [Manutenção de RPO](./rpo.md#token-de-rpo) ações especificas que podem ser aplicadas a _tokens RPO_.

## Configuração de _Include_ (busca de arquivos de definição)

Na visão de `TOTVS: Servers`, acione o menu de contexto e a opção `Include` ou acione `Ctrl`  + `Shift`  + `P` e execute `TOTVS: Include`. Informe a pasta (ou pastas) para a busca dos arquivos de definição, separadas por `;`.

Veja detalhes em [_Includes_ Global](./commands/global-include.md).

Para configurar por servidor, abra para edição o arquivo em modo texto (ícone semelhante a engrenagem no topo da visão) ou acione o menu de contexto e a opção `Configure Server View`.

Localize a definição do servidor na sessão `configurations` e adicione/modifique a chave `includes`, com a lista de pastas a ser utilizada. Veja também [Configuração de Includes](./server.md#configuração-de-includes).

```JSON
{
  ...
  "configurations": [
  {
    "id": "aq9s9aca8qkasjpnxl7rghymvx3bq",
    "type": "totvs_server_protheus",
    ...
    "includes": [
      "C:/totvs/includes1",
      "C:/totvs/includes2",
      "C:/totvs/includes3"
    ],
    ...
  },
  ...
}
```
