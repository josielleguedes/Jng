# 🏦 Sistema Bancário em Python

Sistema bancário simples, executado no terminal, que permite **depositar**, **sacar** e consultar o **extrato** de uma conta. Projeto desenvolvido durante um curso de Python, para praticar os fundamentos da linguagem: variáveis, entrada de dados, condicionais, laços de repetição e formatação de texto.

## O que o sistema faz

| Opção | Operação | Regras |
|---|---|---|
| `1` | **Depositar** | Aceita apenas valores maiores que zero |
| `2` | **Sacar** | Máximo de **R$ 500,00 por saque** e **3 saques por sessão**. Não permite sacar mais que o saldo |
| `3` | **Extrato** | Lista os depósitos e saques realizados e mostra o saldo atual |
| `0` | **Sair** | Encerra o programa |

Se uma operação não for permitida, o sistema avisa o motivo: saldo insuficiente, valor acima do limite, número máximo de saques ou valor inválido.

## Como executar

Você só precisa ter o [Python 3](https://www.python.org/downloads/) instalado. Não há bibliotecas externas.

```bash
python sistema_bancario.py
```

## Exemplo de uso

```text
[1] Depositar
[2] Sacar
[3] Extrato
[0] Sair

=> 1
Informe o valor do depósito: 1000
Depósito de R$ 1000.00 realizado com sucesso!

=> 2
Informe o valor do saque: 200
Saque de R$ 200.00 realizado com sucesso!

=> 3

================ EXTRATO ================
Depósito: R$ 1000.00
Saque: R$ 200.00

Saldo: R$ 800.00
==========================================
```

## Conceitos praticados

- Entrada e saída de dados com `input()` e `print()`
- Estruturas condicionais (`if`, `elif`, `else`)
- Laço `while` para manter o menu ativo
- Strings formatadas (f-strings) e formatação de valores com duas casas decimais
- Regras de negócio: limite por saque, limite de saques e validação de valores

## Próximos passos

- [ ] Separar as operações em funções
- [ ] Cadastrar vários usuários e contas
- [ ] Registrar a data e a hora de cada operação
- [ ] Tratar erros de digitação, como letras no lugar de números

## Autora

**Josielle Guedes** · [Portfólio](https://josielleguedes.github.io/portfolio-josielle/) · [LinkedIn](https://www.linkedin.com/in/josielle-guedes-9760b7131/)
ielle/) · [LinkedIn](https://www.linkedin.com/in/josielle-guedes-9760b7131/)
