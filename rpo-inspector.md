# TDS: Inspeção do RPO

Permite visualizar os objetos (recursos) que encontram-se no _RPO_.

> Em _appServers_ anteriores ao 20.0.0.0 (Harpia) podem apresentar menos informações.

# Requisitos

- Servidor/ambiente conectado
- Usuário autenticado (se requerido)

## Inspetor de Objetos do RPO

Permite visualizar os recursos (arquivos) que fazem parte do _RPO_. Acione o menu de contexto sobre o servidor e acione `Objects Inspector` ou `Ctrl` + `Shift` + `P` e execute `TOTVS: Objects Inspector`.

![Inspector Objects](./images/inspector-objects.png)

## Inspetor de Funções do RPO

Permite visualizar os arquivos que fazem parte do _RPO_. Acione o menu de contexto sobre o servidor e acione `Functions Inspector` ou acione`CTRL + SHIFT + P` e execute `TOTVS: Functions Inspector`.

![Objects and Functions Inspector](./images/inspector-functions.png)

## Notas

1. _Status_: Indica se este recurso foi compilado:
    - `Dev`, recurso compilado com token de compilação de desenvolvimento
    - `Prod`, recurso compilado com token de compilação de produção
    - `NoAuth`, recurso compilado sem token de compilação

2. _RPO_: Indica o repositório de objetos onde encontra-se o recurso, podendo ser:
    - `Default`, _RPO_ indicado na chave `sourcePath`
    - `TLPP`, _RPO_ de suporte a TLPP
    - `Custom`, _RPO_ do usuário indicado na chave `rpoCustom`

Veja também [RPO Múltiplos](https://tdn.totvs.com/display/tec/RPOs+Multiplos).
