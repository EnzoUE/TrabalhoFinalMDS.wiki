# 02 - Requisitos de Utilizador

## Introdução

Os requisitos de utilizador descrevem, de forma abstrata e de alto nível, os serviços que o sistema deve fornecer e as restrições sob as quais deve operar. Estão escritos em linguagem natural para serem compreendidos por todos os stakeholders do projeto.

---

## 01 - Gestão de Autenticação

### 01.1 - Criar Conta
O sistema deve permitir que novos utilizadores(Participantes) criem uma conta fornecendo os seus dados pessoais.

### 01.2 - Autenticar Utilizador
O sistema deve permitir que utilizadores registados(Administradores, Participantes e Operadores) se autentiquem para aceder às funcionalidades do sistema.

### 01.3 - Terminar Sessão
O sistema deve permitir que utilizadores autenticados terminem a sua sessão de forma segura.

---

## 02 - Gestão de Eventos (Administrador)

### 02.1 - Criar Evento
O sistema deve permitir que Administradores criem novos eventos, especificando o seu nome, descrição, local, datas e horário, número máximo de participantes, período de inscrições e custo de entrada.

### 02.2 - Editar Evento
O sistema deve permitir que Administradores editem informações de eventos existentes.

### 02.3 - Cancelar Evento
O sistema deve permitir que Administradores cancelem eventos quando/se necessário.

### 02.4 - Consultar Eventos
O sistema deve permitir que Administradores consultem a lista de todos os eventos criados no sistema.

---

## 03 - Gestão de Fases de Inscrição (Administrador)

### 03.1 - Definir Fases de Inscrição
O sistema deve permitir que Administradores definam diferentes fases de inscrição para cada evento(Early, Late, Durante o Evento), especificando as datas de início e fim de cada fase.

### 03.2 - Definir Preços por Fase
O sistema deve permitir que Administradores definam preços diferentes para cada fase de inscrição, distinguindo entre os participantes estudantes e os não estudantes.

### 03.3 - Transição Automática de Fases
O sistema deve mudar automaticamente a fase de inscrição ativa com base nas datas definidas, sem intervenção manual.

---

## 04 - Gestão de Opções Adicionais (Administrador)

### 04.1 - Criar Opções Adicionais
O sistema deve permitir que Administradores criem opções adicionais para cada evento (como almoço, jantar, coffee-break), especificando descrição, preço e se é obrigatória ou opcional.

### 04.2 - Editar Opções Adicionais
O sistema deve permitir que Administradores editem ou removam opções adicionais de eventos.

---

## 05 - Consulta de Eventos (Participante)

### 05.1 - Listar Eventos Disponíveis
O sistema deve permitir que Participantes consultem a lista de eventos com inscrições abertas.

### 05.2 - Visualizar Detalhes do Evento
O sistema deve permitir que Participantes visualizem informações detalhadas de um evento, incluindo descrição, local, datas, tipos de inscrição disponíveis, preços por fase, opções adicionais e instruções de pagamento.

---

## 06 - Inscrição em Eventos (Participante)

### 06.1 - Inscrever-se em Evento
O sistema deve permitir que Participantes se inscrevam num evento, selecionando o tipo de participante (estudante/não estudante) e escolhendo as opções adicionais desejadas.

### 06.2 - Calcular Valor da Inscrição
O sistema deve calcular automaticamente o valor total da inscrição com base no tipo de participante, fase de inscrição ativa e opções adicionais selecionadas.

### 06.3 - Visualizar Instruções de Pagamento
O sistema deve apresentar ao Participante, após a inscrição, as instruções completas para realizar o pagamento por transferência bancária (IBAN, referência, valor, e afins).

### 06.4 - Consultar Inscrições
O sistema deve permitir que Participantes consultem o estado das suas inscrições em eventos.

### 06.5 - Editar Inscrição Pendente
O sistema deve permitir que os participantes editem os dados da inscrição **apenas** enquanto o estado for "Pendente de Pagamento"

---

## 07 - Gestão de Participantes (Administrador)

### 07.1 - Consultar Lista de Participantes
O sistema deve permitir que Administradores consultem a lista de participantes inscritos em cada evento, visualizando tipo de inscrição, fase aplicada, opções selecionadas, valor a pagar e estado do pagamento.

### 07.2 - Exportar Lista de Participantes
O sistema deve permitir que Administradores exportem a lista de participantes de um evento em formato PDF para apoio à preparação logística e CSV/EXCEL para filtragem e dados editáveis

### 07.2 - Gerir Expirações 
O sistema deve verificar periodicamente as inscrições "Pendentes" e alterar automáticamente o estado para "Expirada" e libertar uma vaga

---

## 08 - Gestão de Pagamentos (Administrador)

### 08.1 - Registar Confirmação de Pagamento
O sistema deve permitir que Administradores registem a confirmação de transferências bancárias recebidas, associando-as às respetivas inscrições.

### 08.2 - Adicionar Notas de Pagamento
O sistema deve permitir que Administradores adicionem notas ou observações relacionadas com pagamentos de inscrições.

### 08.3 - Consultar Estado de Pagamentos
O sistema deve permitir que Administradores consultem o estado de pagamento de todas as inscrições de um evento.

---

## 09 - Check-in no Evento (Operador)

### 09.1 - Procurar Participante
O sistema deve permitir que Operadores procurem participantes por nome ou email.

### 09.2 - Consultar Informação do Participante
O sistema deve permitir que Operadores consultem informações de um participante, incluindo tipo de inscrição, fase aplicada, opções adicionais e estado do pagamento.

### 09.3 - Registar Check-in
O sistema deve permitir que Operadores registem o check-in de participantes cujo pagamento já foi confirmado.

### 09.4 - Registar Pagamento Excecional no Local
O sistema deve permitir que Operadores registem pagamentos excecionais realizados no local do evento, mediante a apresentação do comprovativo da transferência bancária.

---

## 10 - Restrições e Validações

### 10.1 - Validar Capacidade do Evento
O sistema não deve permitir inscrições quando o número máximo de participantes de um evento for atingido.

### 10.2 - Validar Período de Inscrições
O sistema não deve permitir inscrições fora do período global de inscrições definido para o evento.

### 10.3 - Validar Opções Obrigatórias
O sistema deve garantir que, durante a inscrição, todas as opções marcadas como obrigatórias sejam selecionadas/preenchidas pelo Participante.

### 10.4 - Validar Estado de Pagamento
O sistema não deve permitir check-in de participantes cujo pagamento não foi confirmado, exceto em casos de pagamento excecional no local.

---

## 11 - Regras de Acesso

### 11.1 - Acesso às Funcionalidades de Administrador
O sistema deve restringir o acesso às funcionalidades de gestão de eventos, confirmação de pagamentos e exportação de listas apenas a utilizadores com perfil de Administrador.

### 11.2 - Acesso às Funcionalidades de Operador
O sistema deve restringir o acesso às funcionalidades de check-in e registo de pagamentos no local apenas a utilizadores com perfil de Operador.

### 11.3 - Acesso às Funcionalidades de Participante
O sistema deve permitir que Participantes acedam apenas às suas próprias inscrições e eventos públicos disponíveis.

---

## Resumo de Requisitos por Ator

### Administrador (11 requisitos principais)
- Gestão completa de eventos
- Definição de fases e preços
- Gestão de opções adicionais
- Confirmação de pagamentos
- Consulta e exportação de participantes

### Participante (6 requisitos principais)
- Criação de conta
- Consulta de eventos disponíveis
- Inscrição em eventos
- Visualização de instruções de pagamento
- Consulta das próprias inscrições

### Operador (4 requisitos principais)
- Procura de participantes
- Consulta de informação de participantes
- Registo de check-in
- Registo de pagamentos excecionais

---

## Notas Importantes

1. Todos os requisitos devem ser implementados respeitando as decisões de interpretação documentadas na página anterior.

2. As validações (10) são críticas para garantir a integridade dos dados e o correto funcionamento do sistema.

3. As regras de acesso (11) são fundamentais para a segurança e privacidade dos dados dos utilizadores.

4. Requisitos não funcionais (como desempenho e segurança) serão detalhados na página de Requisitos de Sistema.
