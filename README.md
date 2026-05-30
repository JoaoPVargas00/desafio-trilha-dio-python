# Sistema Bancário em Python 💰

Este é um projeto de um sistema bancário simples desenvolvido em Python rodando direto no terminal. O código simula operações básicas de uma conta corrente, além de permitir o cadastro de clientes e a criação de novas contas vinculadas a esses clientes.

## 🚀 Funcionalidades

O sistema conta com um menu interativo que oferece as seguintes operações:

* **Depositar (`d`):** Permite adicionar saldo à conta. Somente valores positivos são aceitos.
* **Sacar (`s`):** Permite a retirada de fundos, respeitando rigorosamente as seguintes regras de negócio:
    * Limite máximo de **3 saques** por execução.
    * Limite de **R$ 500,00** por operação de saque.
    * Validação automática de saldo suficiente antes de concluir a operação.
* **Extrato (`e`):** Exibe o histórico detalhado de todas as movimentações (depósitos e saques) e o saldo atual da conta.
* **Novo Usuário (`nu`):** Cadastra um novo cliente informando nome, data de nascimento, CPF e endereço. O sistema impede o cadastro de usuários duplicados (mesmo CPF).
* **Nova Conta (`nc`):** Cria uma conta corrente (Agência estática `0001` e Número da Conta sequencial) vinculada a um usuário previamente cadastrado.
* **Listar Contas (`lc`):** Exibe uma lista formatada de todas as contas correntes e seus respectivos titulares.
* **Sair (`q`):** Encerra a execução do programa de forma segura.

## 🛠️ Tecnologias Utilizadas

* **Python 3:** Linguagem principal do projeto.
* **Biblioteca `textwrap`:** Utilizada nativamente para a formatação de strings e exibição limpa do menu e das listas no console
