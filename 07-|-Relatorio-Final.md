07-Relatorio-Final

# Sistema de Gestão de Eventos

Este projeto consiste na modelação e arquitetura de um sistema de informação robusto para a gestão de eventos, inscrições, pagamentos e controlo de acessos (check-in). O foco principal foi garantir a integridade dos dados financeiros e a auditabilidade das operações.

## Visão Geral do Projeto

O sistema foi desenhado para resolver problemas comuns na gestão de eventos, tais como:
* Variação de preços baseada na data de inscrição (Fases: Early Bird, Regular, Late).
* Diferenciação de tipos de participantes (Estudantes vs. Não Estudantes).
* Venda de itens adicionais (Merch, Almoços) com registo histórico de preço.
* Rastreabilidade de quem validou pagamentos e quem realizou check-ins.

## Atores do Sistema

Foram identificados três atores principais que interagem com o sistema:

* **Administrador:** Responsável pela gestão integral dos eventos (criação, edição, fases, preços), confirmação de pagamentos e extração de listagens.
* **Participante:** Utilizador que consulta eventos, realiza inscrições, seleciona opções adicionais e consulta o estado da sua participação.
* **Operador:** Ator focado na logística do dia do evento, responsável pelo check-in e resolução de pagamentos excecionais no local.

Optou-se pela utilização de **Herança** para a gestão de atores do sistema. A classe abstrata `Utilizador` centraliza atributos comuns (ID, nome, email, password) e métodos de autenticação.

## Diagrama de Use Cases (UML)

O diagrama abaixo ilustra as interações principais entre os Atores e o Sistema.

![Diagrama de Use Cases]<img width="926" height="753" alt="image" src="https://github.com/user-attachments/assets/af458335-fb23-4e33-99a5-db64ea35a5bd" />

## Diagrama de Classes (UML)

Abaixo apresenta-se o diagrama de classes final, desenhado no Visual Paradigm Community, que reflete a estrutura da base de dados e a lógica de negócio implementada.

![Diagrama de Classes](https://github.com/user-attachments/assets/e96c0c6f-a7cb-4c87-ad48-2be038667026)
