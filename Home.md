# TOTVS Developer Studio para VSCode

<!--[![GitHub stars](https://img.shields.io/github/stars/totvs/tds-vscode?style=plastic)](https://github.com/totvs/tds-vscode/stargazers)
![GitHub top language](https://img.shields.io/github/languages/top/totvs/tds-vscode)
![GitHub Workflow Status](https://img.shields.io/github/workflow/status/totvs/tds-vscode/Deploy%20Extension)
![GitHub last commit](https://img.shields.io/github/last-commit/totvs/tds-vscode)
-->
<!-- prettier-ignore-start -->
[![GitHub license](https://img.shields.io/github/license/totvs/tds-vscode?style=plastic)](https://github.com/totvs/tds-vscode/blob/master/LICENSE)
![Version](https://img.shields.io/visual-studio-marketplace/v/TOTVS.tds-vscode)
![Installs](https://img.shields.io/visual-studio-marketplace/i/TOTVS.tds-vscode)
![Downloads](https://img.shields.io/visual-studio-marketplace/d/TOTVS.tds-vscode)
![Rating](https://img.shields.io/visual-studio-marketplace/stars/TOTVS.tds-vscode)
[![GitHub issues](https://img.shields.io/github/issues/totvs/tds-vscode?style=plastic)](https://github.com/totvs/tds-vscode/issues)
[![GitHub forks](https://img.shields.io/github/forks/totvs/tds-vscode?style=plastic)](https://github.com/totvs/tds-vscode/network)
![Visual Studio Marketplace Last Updated](https://img.shields.io/visual-studio-marketplace/last-updated/TOTVS.tds-vscode)
<!-- markdownlint-disable -->

A extensão do **TOTVS Developer Studio for VS Code (TDS-VSCode)** disponibiliza uma suíte de desenvolvimento para o ecossistema **Protheus/Logix**.

Utilizando os protocolos de comunicação LSP (_Language Server Protocol_) e DAP (_Debug Adapter Protocol_), ambos amplamente utilizados e extensíveis à outras _IDEs_ de mercado, como Atom, Visual Studio, Eclipse, Eclipse Theia, Vim e Emacs.

> - A extensão **TDS-VSCode** somente é suportada por S.O. de 64 bits.
> - Lista de IDEs com suporte ao [LSP](https://microsoft.github.io/language-server-protocol/implementors/tools) e ao [DAP](https://microsoft.github.io/debug-adapter-protocol/implementors/tools).

## Funcionalidades

- Sintaxe destacada
- Comunicação baseada nos protocolos LSP/DAP
- Gerenciamento de [Servidores](./servers.md)
- [Console](./basic-interface.md#console-de-saída-totvs) informativo e notificações
- [Linter](./linter.md) para análise de código estático
- [Edição](./edition.md), [Formatação](./commands/formatting.md) e [Navegação](./dss/dss.md) de arquivos fontes suportados pelo **Protheus**.
- [Compilação](./compilation.md) de fontes, pastas e da área de trabalho
- [Depuração](./debugger.md) e execução
- [Geração](./build-patch.md) e [aplicação](docs/apply-patch.md) de pacotes de atualizações (_patches_)
- [Manutenção](./rpo.md) e [Inspeção](./rpo-inspector.md) do _RPO_
- [Geração de cliente de serviço web](./ws-client-generation.md) (_Web Service_)
- [RPO Seguro](./rpo.md#token-de-rpo)
- [TDS Replay](./tds-replay) para depuração de execução pré-gravada.
- [TDS-Cli](https://github.com/totvs/tds-ls/blob/master/TDS-CLi.md) compilação por linha de comando.
- [Monitoramento](./monitor.md) de servidores
- [API pública](./exported-api.md.md) para extensão de funcionalidades.

## Como Instalar a Extensão

Veja [Instalação](./install.md)

## Sobre o uso de Chaves e _Tokens_ de Compilação

As chaves de compilação ou _tokens_ de compilação empregados na construção do _Protheus/Logix_ e suas funcionalidades, são de uso restrito dos _desenvolvedores_ de cada módulo.

> [!IMPORTANT]
> Em caso de mau uso destas chaves ou _tokens_, por qualquer **outra parte**, que não a referida acima, a mesma irá se responsabilizar, direta ou regressivamente, única e exclusivamente, por todos os prejuízos, perdas, danos, indenizações, multas, condenações judiciais, arbitrais e administrativas e quaisquer outras despesas relacionadas ao mau uso, causados tanto à TOTVS quanto a terceiros, eximindo a TOTVS de toda e qualquer responsabilidade.

## Interoperabilidade entre Sistemas Operacionais

Para melhor interoperabilidade do ecossistema **Protheus** (áreas de trabalho, _smartClient_, _appServer_ e demais componentes) entre os sistemas operacionais suportados pelo **TDS-VSCode** e seus componentes, recomenda-se **veementemente** que pastas e arquivos não contenham caracteres especiais e/ou acentuados e sempre em minúsculas.

> Leia [Convenção para nomenclatura de sistema de arquivos (_File System_) em ambiente _Linux_](https://tdn.totvs.com/x/h8BICw).

## Guia Rápido

> O **VS Code** pode apresentar problemas em suas funcionalidades em sistemas operacionais da linha **Windows Server**.
>
> Veja os requisitos para uso do **VS Code** em [Requirements](https://code.visualstudio.com/docs/supporting/requirements).

### Nunca usei o **VS-Code**

Recomendamos a leitura de:

> - [User Interface](https://code.visualstudio.com/docs/getstarted/userinterface)
> - [Multi-root Workspaces](https://code.visualstudio.com/docs/editor/multi-root-workspaces)
> - [Settings](https://code.visualstudio.com/docs/getstarted/settings)
> - [Basic Edition](https://code.visualstudio.com/docs/editor/codebasics)
> - [Marketplace](https://code.visualstudio.com/docs/editor/extension-gallery)

### Já uso o **VS-Code**

Ao iniciar o **VS Code** com a extensão **TDS-VSCode** instalada, lhe será apresentada uma tela de boas-vindas com configurações mínimas necessárias. Veja [Boas-Vindas: primeiros passos](./welcome/welcome-first-steps.md).

> Caso a tela de boas-vindas não seja apresentada, acesse-a via comando ( `Ctrl` + `Shit` + `P`) e digite `Welcome: Open Walkthrough...`, `Welcome: First steps`.

> Veja também:
> [Interface básica da extensão](./basic-interface.md), antes de iniciar o uso da extensão.
> * [TOTVS - Extensão de desenvolvimento para VSCode (TEC) - Parte 1](https://www.youtube.com/watch?v=MwIu01Ztfvg)
> * [TOTVS - Extensão de desenvolvimento para VSCode (TEC) - Parte 2](https://www.youtube.com/watch?v=Cz4N0XWCXHY)

## Suporte

Veja [Suporte](./SUPPORT.md)

## Desenvolvimento Colaborativo

Para contribuir com o desenvolvimento da extensão, acesse [Git Hub TDS-VSCODE](https://github.com/totvs/tds-vscode), faça um _fork_ do projeto, implemente (ou melhore) a funcionalidade e crie um chamado _Pull Request_ que iremos analisar.

Veja também: [TDS-VSCode - Desenvolvimento colaborativo (TEC)](https://www.youtube.com/watch?v=IGWh5ejxhHU)

## Extensões Recomendadas

Essas extensões são recomendadas para uso com o **TDS-VSCode**, pois adiciona funcionalidades que podem lhe ser bem úteis.

Caso você use alguma extensão que acredita ser útil a outros desenvolvedores AdvPL/Logix, favor abrir um [chamado](https://github.com/totvs/tds-vscode/issues) informando detalhes da extensão e porquê acredita ser útil. Iremos analisar e adicionar a essa lista, se for o caso.

- [Numbered Bookmarks](https://marketplace.visualstudio.com/items?itemName=alefragnani.numbered-boomarks)

  Permite uso de _bookmarks_ no estilo Delphi numerados de 1 a 9.

  ![Toggle](https://github.com/alefragnani/vscode-numbered-bookmarks/raw/master/images/numbered-bookmarks-toggle.png)

<!-- - [Protheus.DOC](https://github.com/totvs/tds-vscode)

  Suporte aos recursos e amostras de documentação TOTVS ProtheusDoc para VsCode.

  ![Protheus.DOC](https://github.com/totvs/tds-vscode/raw/master/images/Example3.gif) -->


## Extensões Incompatíveis

Essas extensões não devem ser utilizadas junto com o **TDS-VS-Code**, pois podem causar mal funcionamento.

Caso você perceba que alguma outra extensão de terceiros está interferindo no **TDS-VSCode**, favor abrir um [chamado](https://github.com/totvs/tds-vscode/issues) informando detalhes da extensão e o problema causado.

- [4gl Outline Dxc](https://www.vsixhub.com/vsix/14295/)
- [advpl-vscode](https://github.com/totvs/advpl-vscode)
- Extensões em geral para Flutter e Dart

## Mantenedor

<table>
  <tr>
    <td align="center"><a href="https://twitter.com/TOTVSDevelopers"><img src="https://avatars2.githubusercontent.com/u/20243897?v=4?s=100" width="100px;" alt=""/><br /><sub><b>TOTVS S.A.</b></sub></a><br /><a href="#maintenance-totvs" title="Maintenance">🚧</a> <a href="#plugin-totvs" title="Plugin/utility libraries">🔌</a> <a href="#projectManagement-totvs" title="Project Management">📆</a></td>
    </tr>
</table>