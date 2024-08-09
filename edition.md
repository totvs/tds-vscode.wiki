# TDS: Edição de Códigos Fontes

## Requisitos

- Projeto aberto
- Pasta na área de trabalho

> Recomenda-se que pastas e arquivos não contenham caracteres especiais e/ou acentuados e sempre em minúsculas de forma a manter a compatibilidade entre os diversos sistemas operacionais suportados pelo **TDS-VSCode** e seus componentes.
> Leia [Convenção para nomenclatura de File System em ambiente Linux](https://tdn.totvs.com/x/h8BICw).

## Edição

Leia o básico da edição em [Basic Edition](https://code.visualstudio.com/docs/editor/codebasics).

## Atalhos

Atalhos específicos do editor de código fontes suportados pela extensão.

| Atalho               | Ação                                           |
| -------------------- | ---------------------------------------------- |
| `Ctrl`+ `F9`         | Compilar[^1] o fonte do editor corrente            |
| `Ctrl`+ `Shift` + `F9` | Recompilar[^2] o fonte do editor corrente          |
| `Ctrl`+ `F10`        | Compilar todos os fontes abertos para edição   |
| `Ctrl`+ `Shift` + `F10`| Recompilar todos os fontes abertos para edição |

[^1]: **Compilar**: compila e envia para o _RPO_ somente se o arquivo foi modificado\
[^2]: **Recompilar**: compila e envia para o _RPO_ independentemente do arquivo ter sido modificado ou não
