# TDS: Manutenção de RPO

> Requisitos

- Servidor/ambiente conectado
- Usuário autenticado (se requerido)

## Desfragmentação de RPO

Selecione o servidor, acione o menu de contexto e a opção `Defrag RPO` ou acione `CTRL + SHIFT + P` e execute `TOTVS: Defrag RPO`.
Aguarde a finalização do processo, que dependendo do tamanho do _RPO_ pode levar vários minutos.

![Defrag RPO](./gifs/DefragRPO.gif)

### Deletar recursos do RPO

Selecione o arquivo ou recurso a ser removido do _RPO_servidor_, acione o menu de contexto e a opção `Delete File/Resource from RPO`. Confirme a operação e aguarde o término.

![Delete File RPO](./gifs/DeleteFromRPO.gif)

## Verificar integridade de RPO

Selecione o servidor, acione o menu de contexto e a opção `RPO Check Integrity` ou acione `CTRL + SHIFT + P` e execute `RPO Check Integrity`. Aguarde a finalização do processo e caso haja alguma ocorrência, você será notificado.

## Token de RPO

> As chaves de compilação ou _tokens_ de compilação empregados na construção do _Protheus_ e suas funcionalidades, são de uso restrito aos _desenvolvedores_ de cada módulo.
>
> Em caso de mau uso destas chaves ou tokens, por qualquer _outra parte_, que não a referida acima, a mesma irá se responsabilizar, direta ou regressivamente, única e exclusivamente, por todos os prejuízos, perdas, danos, indenizações, multas, condenações judiciais, arbitrais e administrativas e quaisquer outras despesas relacionadas ao mau uso, causados tanto à TOTVS quanto a terceiros, eximindo a TOTVS de toda e qualquer responsabilidade.
Explicar ou direcionar para página que explique o _RPO Token_.

> Esse recurso está disponivel em servidores da versão _7.00.210324P_ e superiores.

### Solicitação

A solicitação do _token RPO_ é efetuada via extensão **Engpro Dev Kit (EDK) for VsCode**. Informe-se com o seu superior sobre como obter a extensão.

### Aplicação

A aplicação do _token RPO_ é efetuada pela extensão **Engpro Dev Kit (EDK) for VsCode**.

Na barra de status, acione `RPO Token` ou `Ctrl` + `Shift` + `P` e execute o comando `TOTVS: token`.

![Token Rpo](./images/status-rpo.png)

Selecione a ação desejada entre as disponíveis.

![TOKEN Rpo](./images/actions-rpo.png)

Ao invés de remover um _token_, apenas desabilitá-lo temporariamente passando a não ser utilizado mais nas ações subsequentes. Posteriormente pode reabilitá-lo.

## Outras funcionalidades

### [Inspetor de Objetos](./rpo-inspector-object.md)
### [Inspetor de Funções](./rpo-inspector-functions.md)
### [Aplicação de pacotes de atualização (_patch_)](./apply-patch.md)
### [Geração de pacotes de atualização (_patch_)](./build-patch.md)
### [Log de repositório](./rpo-log.md)
