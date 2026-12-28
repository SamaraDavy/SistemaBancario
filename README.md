# Sistema Bancário — C# e Programação Orientada a Objetos

<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet" alt="Tecnologias utilizadas" />
</p>


Aplicação educacional de console que simula operações bancárias, desenvolvida em C# para praticar os fundamentos da programação orientada a objetos e as regras de negócio.

## Funcionalidades

- Criar contas corrente, poupança e empresarial.
- Realizar depósitos e saques.
- Aplicar rendimento à poupança.
- Solicitar empréstimo na conta empresarial.
- Listar contas e tratar erros de entrada ou saldo insuficiente.

## Conceitos aplicados

- **Abstração e herança:** classe base `ContaBancaria` e classes especializadas.
- **Polimorfismo:** diferentes comportamentos de acordo com o tipo de conta.
- **Encapsulamento:** organização do estado e das operações das contas.
- **Interfaces:** `IRentavel` e `IEmprestavel`.
- **Exceções:** tratamento de saldo insuficiente e entradas inválidas.

## Estrutura

```text
SistemaBancario/
├── Modelos/
│   ├── ContaBancaria.cs
│   ├── ContaCorrente.cs
│   ├── ContaPoupanca.cs
│   ├── ContaEmpresarial.cs
│   └── SaldoInsuficienteException.cs
├── IEmprestavel.cs
├── IRentavel.cs
└── Program.cs
```

## Execução

Pré-requisitos: Git e .NET SDK 8.

```bash
git clone https://github.com/SamaraDavy/SistemaBancario.git
cd SistemaBancario
dotnet run
```

Escolha uma opção no menu para testar as operações. Os dados são mantidos em memória durante a execução; este é um simulador educacional e não uma aplicação financeira real.

## Evolução dos estudos

O repositório [SistemaBancario_API](https://github.com/SamaraDavy/SistemaBancario_API) demonstra a evolução da prática de C# para APIs REST, persistência em banco de dados e autenticação.


## Autoria

Samara Davy · [GitHub](https://github.com/SamaraDavy) · [LinkedIn](https://www.linkedin.com/in/samaradavy)
