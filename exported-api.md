# TDS: API pública

Ao instalar a extensão **TDS-VScode** é possível acessar as seguintes _APIs_ públicas.

> _APIs_ não documentadas **não** devem ser utilizadas sem falar com equipe responsável. 

## generatePPO

Obtém o arquivo pré-compilado (_PPO_) do arquivo informado.

Sintaxe: `generatePPO(filePath: string, options?: any): Promise<string>`

| Parâmetro | Descrição |
| --------- | --------- |
| `filePath: string` | Caminho completo do arquivo a ser processado. |
| `options?: any` | Código de página com o qual o retorno deve ser codificado. Se omitido, será utilizado CP1252. |

| Retorno   | Descrição |
| --------- | --------- |
| `Promise<string>` | Conteúdo do _PPO_ gerado. |

