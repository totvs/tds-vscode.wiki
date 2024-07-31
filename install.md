# TDS: Instalação da Extensão **TDS-VSCode**

## Requisitos de sistema

O **TDS-VsCode** depende do bom funcionamento do próprio **VS-Code**. Consulte a lista de requisitos de sistema para o **VS-Code** em [Requirements](https://code.visualstudio.com/docs/supporting/requirements).

> Temos relatos indicando problemas no uso em ambientes **Windows Server** que não são homologados para uso do **VS-Code**.

## Procurando pela Extensão

Você pode procurar e instalar extensões de dentro do **VS-Code**. Abra a visão `Extensões` acionando o  ícone semelhante a um quadrado com outros destacado na barra de atividades ou acione o comando pelo atalho `Ctrl`+`Shift`+`X`.

![Ícone da Visão Extensões](./images/extensions-view-icon.png)

Na caixa de busca, digite **tds-vscode**. Selecione a extensão **TOTVS Developer Studio for VSCode (AdvPL, TLPP e 4GL)**.

## Instalando a extensão

Para instalar a extensão, selecione a ação `Instalar`. Após completar a instalação, a ação `Instalar` será alterado para `Gerenciar` (ícone semelhante a uma engrenagem).

## Instalando de um Arquivo VSIX

> VSIX: Pacote de software, com a implementação de funcionalidades que compõem uma extensão para o **VS-Code**.

Você pode instalar manualmente uma extensão do **VS-Code** empacotada em um arquivo `.VSIX`, acionando comando `Extensions: Install from VSIX...`. Selecione o arquivo `.VSIX`, confirme o processo e aguarde (um relógio aparece em cima do ícone de extensões).

Se preferir, pode instalar via linha de comando.

```console
> code --install-extension tds-vscode-1.0.0.vsix
```

## Revertendo uma atualização

Se for necessário reverter uma atualização, acionar a ação `Gerenciar`, ação `Install Specified Version` e selecione a versão  desejada.

## Desinstalando a extensão

Para desinstalar a extensão, acionar a ação `Gerenciar`, ação `Uninstall`.
