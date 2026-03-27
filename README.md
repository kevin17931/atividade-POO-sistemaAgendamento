# Sistema de Agendamento Geral

## 1. Apresentação:
O Sistema de Agendamento é uma aplicação que será desenvolvida com o propósito de gerenciar e organizar de maneira efetiva seus compromissos pessoais ou de trabalho. Sempre viabilizando as prioridades do seu dia a dia.
Permitindo em sua interface que os usuários criem, visualizem, editem e removam agendamentos, otimizando o controle de tarefas e horários de maneira intuitiva.

## 2. Objetivo do Projeto:
O objetivo do sistema é facilitar o gerenciamento de compromissos em diferentes contextos, como:
* Consultas.
* Reuniões.
* Serviços.
* Eventos pessoais ou profissionais.

## 3. Funcionalidades Básicas (CRUD):
1. Criar novos agendamentos.
2. Visualizar lista de compromissos.
3. Editar informações de um agendamento.
4. Remover agendamentos.
5. Buscar compromissos por data ou descrição.

## 4. Diagrama UML Básico:
![Diagrama UML](exemplo-basico-UML.png)

## 5. Tecnologias Utilizadas:
* PHP  ( para o Backend do projeto).
* HTML5, CSS3 e JavaScript ( para o Frontend do projeto ).
* MySQL ( para o armazenamento de dados ).

## 6. Estrutura de Arquivos do Projeto:
```bash
sistema-agendamento
 ┣ public
 ┃ ┣ css
 ┃ ┣ js
 ┣ src
 ┃ ┣ controllers
 ┃ ┣ models
 ┃ ┣ routes
 ┃ ┗ config
 ┗ README.md
```
### Descrição de cada Pastas
* **public/** → Ponto de entrada do sistema (frontend)
* **css/** → Estilos da aplicação
* **js/** → Scripts do frontend
* **src/** → Núcleo da aplicação (backend)
  * **controllers/** → Regras de negócio
  * **models/** → Representação dos dados
  * **routes/** → Definição das rotas
  * **config/** → Configuração de banco de dados

## Autor:
Projeto feito por Kevin, desenvolvido para fins acadêmicos.

