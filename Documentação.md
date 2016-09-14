# Engenharia de Requisitos

As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem
um bilhete quando um cliente insere a quantia correta para pagar a passagem. As
máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda
sua operação.

## Catálogo dos Atores

| Ator          | Descrição     |
| ------------- |:-------------:|
| Cliente       | Usuário da máquina de vender bilhetes. |

## Diagrama dos Casos de Uso

![Diagrama de Casos de Uso](http://i.imgur.com/SaJ65jx.png)

## Especificação dos Casos de Uso

###  CSU01 – Inserir dinheiro

| Informação | Descrição |
| ------------- |:-------------:|
| Atores | Cliente |
| Sumário | Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda. |
| Complexidade | Médio |
| Regras de Negócio | - |
| Pré-condições | - |
| Pós-condição | O valor inserido é adicionado ao saldo total disponível. |
| Pontos de Inclusão | - |
| Pontos de Extensão | - |

* Fluxo Principal

| Ações do Ator | Ações do Sistema |
| ------------- |:-------------:|
| 1. O Cliente insere uma nota de papelmoeda. | - |
| - | 2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes. |
| - | 3. O Sistema valida a nota de papel-moeda inserida. |
| - | 4. O Sistema adiciona o valor ao saldo disponível |
| - | 5. O Sistema informa que a nota de papelmoeda foi aceita |
| - | 6. O sistema informa o saldo atual. Caso de Uso é encerrado |

* Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda

| Ações do Ator | Ações do Sistema |
| ------------- |:-------------:|
| - | 1. O Sistema devolve a nota de papelmoeda. |
| - | 2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida. |
| 3. O Cliente retira a nota de papel-moeda | - |
| - | 4. Volta ao passo 6 do Fluxo Principal. |

### CSU02 – Solicitar bilhete

| Informação | Descrição |
| ------------- |:-------------:|
| Atores | Cliente |
| Sumário | Um único bilhete de transporte é impresso. |
| Complexidade | Fácil |
| Regras de Negócio | - |
| Pré-condições | - |
| Pós-condição | Um bilhete é impresso e seu valor é debitado do saldo disponível. |
| Pontos de Inclusão | - |
| Pontos de Extensão | - |

* Fluxo Principal

| Ações do Ator | Ações do Sistema |
| ------------- |:-------------:|
| 1. O Cliente solicita impressão do bilhete de transporte. | - |
| - | 2. O Sistema verifica o saldo e emite o bilhete. |
| - | 3. O sistema informa o saldo atual. Caso de Uso é encerrado. |

* Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.

| Ações do Ator | Ações do Sistema |
| ------------- |:-------------:|
| - | 1. O Sistema informa que o saldo é insuficiente. |
| - | 2. Volta ao passo 3 do Fluxo Principal. |

### CSU03 – Solicitar troco

| Informação | Descrição |
| ------------- |:-------------:|
| Atores | Cliente |
| Sumário | O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda. |
| Complexidade | Fácil |
| Regras de Negócio | - |
| Pré-condições | - |
| Pós-condição | O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado. |
| Pontos de Inclusão | - |
| Pontos de Extensão | - |

* Fluxo Principal

| Ações do Ator | Ações do Sistema |
| ------------- |:-------------:|
| 1. O Cliente solicita devolução do saldo restante como troco. | - |
| - | 2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papelmoeda. |
| - | 3. O Sistema zera o valor do saldo. |
| - | 4. O sistema informa o saldo atual. Caso de Uso é encerrado. |

## Protótipos

### Tela Principal

![](http://i.imgur.com/bi244fS.png)

# Projeto Orientado a Objetos

## Diagrama de Classes Principal

![](http://i.imgur.com/63A9B6t.png)

## Diagrama de Classes de interação

![](http://i.imgur.com/sCSPEjS.png)

## Diagrama de Seqüência – Inserir dinheiro

![](http://i.imgur.com/jexNm0n.png)

## Diagrama de Seqüência – Solicitar bilhete

![](http://i.imgur.com/4C2PqTH.png)

## Diagrama de Seqüência – Solicitar troco

![](http://i.imgur.com/QfQhFpL.png)

---

**É importante salientar que estes diagramas representam apenas o fluxo principal dos casos de uso.**









