07-Relatorio-Final

# Sistema de Gestão de Eventos

Este projeto consiste na modelação e arquitetura de um sistema de informação robusto para a gestão de eventos, inscrições, pagamentos e controlo de chegada aos eventos(check-in). O foco principal foi garantir o funcionamento correto do sistema como um todo, garantido o funcionamento de todas as operações.

## Visão Geral do Projeto

O sistema foi desenhado para resolver problemas comuns na gestão de eventos, tais como:
* Variação de preços baseada na data de inscrição (Fases: Early Bird, Regular, Late).
* Diferenciação de tipos de participantes (Estudantes vs. Não Estudantes).
* Venda de itens adicionais (Almoços, Cafés e afins).
* Rastreamento de quem validou pagamentos e quem realizou check-ins.

## Atores do Sistema

Foram identificados três atores principais que interagem com o sistema:

* **Administrador:** Responsável pela gestão integral dos eventos(criação, edição, fases, preços), confirmação de pagamentos, entre oturas operações.
* **Participante:** Utilizador que consulta eventos, realiza inscrições, seleciona opções adicionais e consulta o estado da sua participação.
* **Operador:** Ator focado na logística do dia do evento, responsável pelo check-in e resolução de pagamentos excepcionais no local.

Optou-se pela utilização de **Herança** para a gestão de atores do sistema. A classe abstrata `Utilizador` centraliza atributos comuns (ID, nome, email, password) e métodos de autenticação.

## Diagrama de Use Cases (UML)

O diagrama abaixo ilustra as interações principais entre os Atores e o Sistema.

![Diagrama de Use Cases](https://github.com/user-attachments/assets/af458335-fb23-4e33-99a5-db64ea35a5bd)

## Diagrama de Classes (UML)

Abaixo apresenta-se o diagrama de classes final, desenhado no Visual Paradigm Community, que reflete a estrutura da base de dados e a lógica de negócio implementada.

![Diagrama de Classes](https://github.com/user-attachments/assets/e96c0c6f-a7cb-4c87-ad48-2be038667026)

## Decisões de Interpretação e Design

Visto que a descrição do sistema apresentava alguns pontos em aberto, foram tomadas as seguintes decisões para garantir a consistência do projeto, conforme exigido na avaliação:

* **D1 - Operador Distinto:** O Operador foi modelado como um ator separado do Administrador. Isto permite restringir permissões (o staff do check-in não deve poder alterar preços ou cancelar eventos por exemplo).
* **D2 - Autenticação Obrigatória:** Todos os participantes devem criar conta antes de se inscreverem, isto é necessário para garantir o histórico de inscrições e a segurança dos dados pessoais.
* **D3 - Fases Automáticas:** A transição entre fases de inscrição (Early/Late) é gerida automaticamente pelo sistema com base na data atual, evitando erros manuais de cálculo de preço.
* **D4 - Pagamento Excecional:** O pagamento no local é tratado como uma exceção gerida exclusivamente pelo Operador; o fluxo normal exige sempre transferência bancária prévia.
* **D5 - Exportação:** As listagens de participantes são geradas em formato PDF para garantir consistência visual na impressão e apoio logístico.

## Requisitos de Utilizador

### Administrador
* **RU01:** Criar, editar e cancelar eventos (definindo local, datas, capacidade e IBAN).
* **RU02:** Definir as 3 fases de inscrição e respetivos preços diferenciados para Estudantes e Não Estudantes.
* **RU03:** Criar e gerir opções adicionais (ex: almoços, kits), definindo se são obrigatórias ou opcionais.
* **RU04:** Consultar a lista de inscritos detalhada e exportar os dados para PDF.
* **RU05:** Confirmar manualmente os pagamentos no sistema após verificação da transferência bancária.

### Participante
* **RU06:** Criar conta pessoal e efetuar autenticação no sistema.
* **RU07:** Consultar eventos disponíveis e visualizar detalhes (preços, descrição).
* **RU08:** Realizar inscrição, selecionando o tipo de participante e opções adicionais.
* **RU09:** Visualizar instruções de pagamento (IBAN e Referência) e consultar o estado da inscrição.

### Operador
* **RU10:** Procurar participantes por nome ou email no dia do evento.
* **RU11:** Registar o check-in de participantes (apenas se o estado for "Pago").
* **RU12:** Registar pagamentos excecionais realizados no local mediante comprovativo.

## Requisitos de Sistema

### Funcionais
* **RS01 - Cálculo Automático:** O sistema deve calcular o valor total a pagar somando o preço da fase ativa (para o tipo de participante) com o valor das opções adicionais selecionadas.
* **RS02 - Bloqueio de Capacidade:** O sistema deve impedir novas inscrições automaticamente assim que o número máximo de participantes do evento for atingido.
* **RS03 - Validação de Datas:** O sistema deve validar cronologicamente as datas (Fim > Início) e garantir que as fases de inscrição estão contidas no período global do evento.

### Não-Funcionais
* **RNF01 - Segurança:** As passwords dos utilizadores devem ser armazenadas na base de dados com encriptação robusta.
* **RNF02 - Controlo de Acessos:** O sistema deve restringir o acesso a funcionalidades críticas (como confirmar pagamentos) apenas a utilizadores com o perfil correto (RBAC).
* **RNF03 - Portabilidade:** O sistema deve permitir a exportação de relatórios em formato standard (PDF) compatível com qualquer dispositivo.

## Descrição dos Use Cases Principais

| Use Case | Ator Principal | Fluxo Resumido |
| :--- | :--- | :--- |
| **Gerir Eventos** | Administrador | 1. O Administrador define os dados do evento, fases e preços.<br>2. O sistema valida as datas e capacidade.<br>3. O evento fica registado e disponível. |
| **Inscrever** | Participante | 1. O Participante seleciona o evento e o tipo de bilhete.<br>2. Escolhe opções adicionais.<br>3. O sistema calcula o total.<br>4. A inscrição fica em estado "Pendente" até pagamento. |
| **Confirmar Pagamento** | Administrador | 1. O Administrador verifica o extrato bancário (externo).<br>2. Localiza a inscrição pendente no sistema.<br>3. Altera o estado para "Pago". |
| **Realizar Check-in** | Operador | 1. O Operador pesquisa o participante.<br>2. Verifica se o estado é "Pago".<br>3. Regista a entrada no sistema.<br>*(Extensão: Se não pago, regista pagamento local)*. |

## Conclusão

Este relatório apresentou a especificação técnica completa do sistema **Eventastic**, desenhado para centralizar e modernizar a gestão de eventos da instituição.

Através da modelação apresentada (Diagramas de Use Cases e Classes) e da definição rigorosa dos requisitos, foi possível estruturar uma solução que resolve os problemas de dispersão de dados e controlo financeiro identificados inicialmente. O sistema proposto garante:
1.  **Integridade Financeira:** Através do controlo estrito de transferências bancárias e fases de inscrição.
2.  **Flexibilidade:** Permitindo a gestão simultânea de múltiplos eventos com configurações distintas.
3.  **Eficiência Operacional:** Agilizando o processo de check-in e validação de participantes.

Com esta documentação, considera-se encerrada a fase de modelação e design, reunindo-se todas as condições necessárias para avançar para a fase de implementação do backend.