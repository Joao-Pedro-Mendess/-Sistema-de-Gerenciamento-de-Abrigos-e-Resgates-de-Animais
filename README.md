# Sistema de Gerenciamento de Abrigos e Resgates de Animais

## Sobre o projeto

Este projeto foi desenvolvido com o objetivo de criar um sistema para auxiliar no gerenciamento de abrigos e resgates de animais. Através dele, é possível organizar informações sobre os animais, usuários, adoções, saúde, atividades e notificações.

O sistema foi desenvolvido utilizando a linguagem Java, colocando em prática os conceitos de Programação Orientada a Objetos que foram estudados durante as aulas.

## Funcionalidades

O sistema possui as seguintes funcionalidades:

- **Gerenciamento de usuários:** cadastro e gerenciamento dos usuários do sistema.
- **Gerenciamento de animais:** cadastro e controle das informações dos animais resgatados.
- **Gerenciamento de adoções:** registro, acompanhamento, aprovação e rejeição de solicitações de adoção.
- **Gerenciamento de saúde:** controle das informações de saúde, consultas, vacinas e histórico médico dos animais.
- **Gerenciamento de atividades:** organização e gerenciamento das atividades realizadas no abrigo.
- **Notificações:** envio de notificações relacionadas às operações do sistema.
- **Relatórios:** geração de relatórios sobre animais, adoções, atividades e saúde.

## Tecnologias utilizadas

- Java
- Programação Orientada a Objetos
- IntelliJ IDEA / outras IDEs compatíveis com Java

## Organização do projeto

O código-fonte está organizado em pacotes dentro da pasta `src`:

- `abrigo`: contém a classe principal `Main`.
- `modelo`: contém as classes que representam os elementos do sistema.
- `servico`: contém as regras e operações do sistema.
- `ui`: contém os menus de interação com o usuário.
- `excecoes`: contém as exceções personalizadas.
- `util`: contém classes auxiliares utilizadas no sistema.

## Como executar o projeto

Para executar o sistema, é necessário ter o Java JDK instalado no computador.

**1.** Baixe e extraia o arquivo ZIP do projeto.

**2.** Abra a pasta do projeto em uma IDE compatível com Java ou pelo terminal.

**3.** Para compilar pelo terminal, execute o comando:

```bash
javac -encoding UTF-8 -d out $(find src -name "*.java")
```

No Windows PowerShell, também é possível utilizar:

```powershell
Get-ChildItem -Recurse src -Filter *.java | ForEach-Object { $_.FullName } | Out-File sources.txt
javac -encoding UTF-8 -d out @sources.txt
```

**4.** Depois da compilação, execute o programa com:

```bash
java -cp out abrigo.Main
```

## Considerações finais

O desenvolvimento deste projeto foi uma oportunidade de colocar em prática os conhecimentos adquiridos durante as aulas de Programação Orientada a Objetos. Durante a implementação, trabalhamos com conceitos como classes, objetos, encapsulamento, herança, polimorfismo, interfaces e tratamento de exceções.

O objetivo foi desenvolver um sistema organizado e que pudesse atender às principais necessidades de gerenciamento de um abrigo de animais.
