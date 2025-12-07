# 03 - Requisitos de Sistema

## Introdução

Os requisitos de sistema especificam de forma detalhada e precisa as funcionalidades do sistema, os seus serviços e as restrições operacionais. Estes requisitos são mais técnicos que os requisitos de utilizador e servem de base para a implementação do sistema.

---

## Requisitos Funcionais

### 01 - Gestão de Utilizadores e Autenticação

#### 01.1 - Registo de Participante
- O sistema deve permitir o registo de novos participantes através de um formulário que captura: nome completo, email (único), password (mínimo 8 caracteres), tipo de participante (Estudante/Não Estudante), contacto telefónico.
- O sistema deve validar o formato do email e garantir que não existem emails duplicados na base de dados.
- O sistema deve encriptar a password antes de a armazenar na base de dados.
- Após registo bem-sucedido, o sistema deve criar uma sessão e autenticar automaticamente o utilizador.

#### 01.2 - Autenticação de Utilizador
- O sistema deve permitir a autenticação através de email e password.
- O sistema deve verificar as credenciais contra os dados armazenados na base de dados.
- O sistema deve criar uma sessão para utilizadores autenticados com sucesso.
- O sistema deve retornar erro específico em caso de credenciais inválidas.
- O sistema deve identificar o tipo de utilizador (Administrador/Participante/Operador) e carregar as permissões correspondentes.

#### 01.3 - Gestão de Sessão
- O sistema deve manter a sessão ativa enquanto o utilizador estiver a interagir com o sistema.
- O sistema deve permitir que o utilizador termine a sessão explicitamente (logout).
- O sistema deve limpar todos os dados de sessão quando o utilizador faz logout.

---

### 02 - Gestão de Eventos

#### 02.1 - Criar Evento
- O sistema deve permitir que Administradores criem eventos fornecendo:
  - Nome do evento (obrigatório, máximo 200 caracteres)
  - Descrição (obrigatório, texto longo)
  - Local (obrigatório, máximo 300 caracteres)
  - Data de início (obrigatório, formato: YYYY-MM-DD HH:MM)
  - Data de fim (obrigatório, formato: YYYY-MM-DD HH:MM)
  - Número máximo de participantes (obrigatório, inteiro positivo)
  - Data de início das inscrições (obrigatório)
  - Data de fim das inscrições (obrigatório)
  - Informações de pagamento: IBAN, referência, observações (todos obrigatórios)
- O sistema deve validar que a data de fim é posterior à data de início.
- O sistema deve validar que o período de inscrições está contido no intervalo antes do evento.
- O sistema deve atribuir automaticamente um identificador único ao evento.
- O sistema deve registar a data e hora de criação do evento e o administrador criador.

#### 02.2 - Editar Evento
- O sistema deve permitir que Administradores editem qualquer campo de um evento existente.
- O sistema deve validar as mesmas regras aplicadas na criação.
- O sistema deve registar a data e hora da última modificação.
- O sistema deve permitir edição apenas se o utilizador autenticado for Administrador.

#### 02.3 - Cancelar Evento
- O sistema deve permitir que Administradores marquem um evento como "Cancelado".
- O sistema deve manter o registo do evento cancelado na base de dados.
- O sistema não deve permitir novas inscrições em eventos cancelados.
- O sistema deve registar a data e hora de cancelamento.

#### 02.4 - Listar Eventos
- O sistema deve permitir que Administradores visualizem todos os eventos (ativos e cancelados).
- O sistema deve permitir filtrar eventos por estado (ativo/cancelado) e por data.
- O sistema deve apresentar: nome, local, data, número de inscrições, capacidade máxima e estado.

---

### 03 - Gestão de Fases de Inscrição

#### 03.1 - Definir Fases de Inscrição
- O sistema deve permitir que Administradores definam 3 fases para cada evento:
  - **Early**: Data início, data fim, preço estudante, preço não-estudante
  - **Late**: Data início, data fim, preço estudante, preço não-estudante
  - **Durante Evento**: Data início, data fim, preço estudante, preço não-estudante
- O sistema deve validar que as datas das fases não se sobrepõem.
- O sistema deve validar que todas as fases estão contidas no período global de inscrições do evento.
- O sistema deve validar que os preços são valores numéricos positivos.

#### 03.2 - Determinar Fase Ativa
- O sistema deve calcular automaticamente qual a fase de inscrição ativa no momento, comparando a data/hora atual com as datas definidas para cada fase.
- O sistema deve retornar "Fora do Período" se nenhuma fase estiver ativa.
- O sistema deve usar a fase ativa para calcular o preço da inscrição.

---

### 04 - Gestão de Opções Adicionais

#### 04.1 - Criar Opção Adicional
- O sistema deve permitir que Administradores criem opções adicionais para um evento, especificando:
  - Nome da opção (obrigatório, máximo 100 caracteres)
  - Descrição (opcional, máximo 500 caracteres)
  - Preço (obrigatório, numérico positivo ou zero)
  - Tipo (obrigatório: Opcional/Obrigatória)
- O sistema deve associar a opção ao evento específico.
- O sistema deve atribuir um identificador único à opção.

#### 04.2 - Editar Opção Adicional
- O sistema deve permitir que Administradores editem qualquer campo de uma opção adicional existente.
- O sistema deve validar as mesmas regras aplicadas na criação.

#### 04.3 - Remover Opção Adicional
- O sistema deve permitir que Administradores removam opções adicionais de eventos.
- O sistema deve validar se a opção não está associada a inscrições existentes antes de remover.
- Se existirem inscrições associadas, o sistema deve marcar a opção como "Inativa" em vez de a remover.

---

### 05 - Consulta de Eventos (Participante)

#### 05.1 - Listar Eventos Disponíveis
- O sistema deve apresentar aos Participantes apenas eventos com:
  - Estado "Ativo" (não cancelados)
  - Período de inscrições em curso (data atual entre início e fim das inscrições)
  - Capacidade disponível (número de inscrições confirmadas < máximo de participantes)
- O sistema deve apresentar: nome, data, local, descrição resumida (primeiros 200 caracteres).
- O sistema deve ordenar os eventos por data de início (mais próximos primeiro).

#### 05.2 - Visualizar Detalhes do Evento
- O sistema deve apresentar toda a informação do evento:
  - Nome, descrição completa, local, datas e horários
  - Número de vagas disponíveis (máximo - inscrições confirmadas)
  - Fase de inscrição atual e preços correspondentes
  - Lista de opções adicionais disponíveis com preços
  - Instruções de pagamento (IBAN, referência, observações)

---

### 06 - Inscrição em Eventos

#### 06.1 - Criar Inscrição
- O sistema deve permitir que Participantes se inscrevam em eventos disponíveis.
- O sistema deve verificar se o Participante já tem inscrição ativa no evento (não permitir duplicados).
- O sistema deve verificar se ainda há capacidade disponível.
- O sistema deve verificar se o período de inscrições está ativo.
- O sistema deve registar:
  - ID do participante
  - ID do evento
  - Tipo de participante (Estudante/Não Estudante)
  - Fase de inscrição ativa no momento
  - Data e hora da inscrição
  - Estado inicial: "Pendente de Pagamento"

#### 06.2 - Selecionar Opções Adicionais
- O sistema deve permitir que o Participante selecione opções adicionais durante a inscrição.
- O sistema deve validar que todas as opções obrigatórias foram selecionadas.
- O sistema deve registar cada opção selecionada associada à inscrição.

#### 06.3 - Calcular Valor Total
- O sistema deve calcular automaticamente o valor total da inscrição:
  - **Valor Base** = Preço da fase ativa para o tipo de participante
  - **Valor Opções** = Soma dos preços de todas as opções selecionadas
  - **Valor Total** = Valor Base + Valor Opções
- O sistema deve armazenar o valor total calculado na inscrição.
- O sistema deve apresentar o valor total ao Participante antes da confirmação.

#### 06.4 - Apresentar Instruções de Pagamento
- Após confirmar a inscrição, o sistema deve apresentar:
  - Número da inscrição (identificador único)
  - Valor total a pagar
  - IBAN para transferência
  - Referência a incluir na transferência
  - Observações adicionais
  - Prazo para pagamento (data fim das inscrições)

#### 06.5 - Consultar Inscrições do Participante
- O sistema deve permitir que Participantes visualizem lista das suas inscrições.
- Para cada inscrição, o sistema deve apresentar:
  - Nome do evento, data
  - Valor total pago
  - Estado do pagamento
  - Opções adicionais selecionadas
  - Data da inscrição

---

### 07 - Gestão de Inscrições (Administrador)

#### 07.1 - Listar Inscrições de Evento
- O sistema deve permitir que Administradores visualizem todas as inscrições de um evento específico.
- Para cada inscrição, o sistema deve apresentar:
  - Nome do participante, email, contacto
  - Tipo de participante
  - Fase de inscrição aplicada
  - Opções adicionais selecionadas
  - Valor total
  - Estado do pagamento
  - Data da inscrição
- O sistema deve permitir filtrar por estado de pagamento.
- O sistema deve permitir ordenar por data de inscrição ou nome do participante.

#### 07.2 - Exportar Lista de Participantes
- O sistema deve permitir que Administradores exportem a lista de inscrições em formato PDF.
- O PDF deve conter:
  - Cabeçalho com nome do evento, data, local
  - Tabela com: Nome, Email, Tipo, Opções Adicionais, Estado de Pagamento
  - Total de inscrições e valor total arrecadado
  - Data e hora de geração do relatório
- O sistema deve incluir apenas inscrições com estado "Paga" ou "Check-in Realizado".

---

### 08 - Gestão de Pagamentos

#### 08.1 - Confirmar Pagamento
- O sistema deve permitir que Administradores marquem uma inscrição como "Paga".
- O sistema deve registar:
  - Data de confirmação do pagamento
  - Valor recebido (deve coincidir com valor da inscrição)
  - Método: "Transferência Bancária"
  - Observações (opcional)
  - ID do administrador que confirmou
- O sistema deve alterar o estado da inscrição de "Pendente de Pagamento" para "Paga".

#### 08.2 - Adicionar Notas ao Pagamento
- O sistema deve permitir que Administradores adicionem ou editem notas relacionadas com o pagamento de uma inscrição.
- As notas devem ser texto livre (máximo 1000 caracteres).
- O sistema deve registar a data e hora da adição/edição da nota.

#### 08.3 - Consultar Pagamentos Pendentes
- O sistema deve permitir que Administradores visualizem lista de todas as inscrições com estado "Pendente de Pagamento" para um evento.
- O sistema deve calcular e apresentar o valor total pendente de confirmação.

---

### 09 - Check-in no Evento

#### 09.1 - Procurar Participante
- O sistema deve permitir que Operadores procurem participantes por:
  - Nome (pesquisa parcial, case-insensitive)
  - Email (pesquisa exata)
- A pesquisa deve ser restrita a inscrições de um evento específico selecionado.
- O sistema deve apresentar lista de resultados com: Nome, Email, Estado de Pagamento, Check-in Realizado.

#### 09.2 - Visualizar Detalhes do Participante
- O sistema deve permitir que Operadores visualizem informação detalhada de uma inscrição:
  - Dados do participante (nome, email, contacto)
  - Tipo de participante
  - Fase de inscrição
  - Opções adicionais selecionadas
  - Estado do pagamento
  - Data de confirmação do pagamento (se aplicável)
  - Estado do check-in

#### 09.3 - Registar Check-in
- O sistema deve permitir que Operadores registem o check-in de um participante.
- O sistema deve validar que o pagamento foi confirmado antes de permitir check-in.
- O sistema deve registar:
  - Data e hora do check-in
  - ID do operador que registou
- O sistema deve alterar o estado da inscrição para "Check-in Realizado".
- O sistema não deve permitir registar check-in duplicado para a mesma inscrição.

#### 09.4 - Registar Pagamento no Local
- O sistema deve permitir que Operadores registem pagamentos excecionais no local.
- O sistema deve:
  - Marcar o método de pagamento como "No Local"
  - Registar observação: "Comprovativo apresentado ao Operador [Nome]"
  - Alterar estado de pagamento para "Paga"
  - Registar data, hora e ID do operador
  - Permitir imediatamente o registo de check-in
- Este processo deve ser restrito a situações excecionais no dia do evento.

---

## Requisitos Não-Funcionais

### RNF01 - Usabilidade

#### RNF01.1 - Interface Intuitiva
- O sistema deve ter uma interface clara e intuitiva, minimizando o número de cliques necessários para completar tarefas comuns.
- Mensagens de erro devem ser claras e indicar como corrigir o problema.

#### RNF01.2 - Feedback Visual
- O sistema deve fornecer feedback visual imediato para todas as ações do utilizador (ex: botões de loading, mensagens de sucesso/erro).

---

### RNF02 - Desempenho

#### RNF02.1 - Tempo de Resposta
- O sistema deve responder a pedidos de consulta em menos de 2 segundos em condições normais.
- Operações de escrita (criar, editar) devem completar em menos de 3 segundos.

#### RNF02.2 - Cálculo de Preços
- O cálculo do valor da inscrição deve ser instantâneo (menos de 500ms).

---

### RNF03 - Segurança

#### RNF03.1 - Encriptação de Passwords
- O sistema deve armazenar passwords encriptadas usando algoritmo seguro (ex: bcrypt, SHA-256).
- O sistema nunca deve apresentar passwords em texto simples.

#### RNF03.2 - Controlo de Acesso
- O sistema deve validar permissões em cada operação, garantindo que utilizadores apenas acedem a funcionalidades do seu perfil.
- Tentativas de acesso não autorizado devem ser registadas.

#### RNF03.3 - Sessões Seguras
- O sistema deve implementar gestão segura de sessões com tokens.
- Sessões devem expirar após período de inatividade (sugestão: 30 minutos).

---

### RNF04 - Fiabilidade

#### RNF04.1 - Integridade de Dados
- O sistema deve garantir consistência dos dados através de validações e transações.
- Operações críticas (confirmação de pagamento, check-in) devem ser transacionais.

#### RNF04.2 - Tratamento de Erros
- O sistema deve tratar todos os erros de forma adequada, apresentando mensagens apropriadas ao utilizador.
- Erros críticos devem ser registados para análise posterior.

---

### RNF05 - Manutenibilidade

#### RNF05.1 - Código Estruturado
- O sistema deve ser desenvolvido seguindo boas práticas de programação orientada a objetos.
- O código deve ser modular e bem documentado.

#### RNF05.2 - Base de Dados
- O sistema deve usar base de dados relacional com esquema bem definido.
- Deve haver documentação do modelo de dados.

---

### RNF06 - Portabilidade

#### RNF06.1 - Independência de Plataforma
- O sistema backend deve ser independente de plataforma, podendo executar em diferentes sistemas operativos.

---

### RNF07 - Escalabilidade

#### RNF07.1 - Capacidade
- O sistema deve suportar pelo menos 1000 utilizadores registados.
- O sistema deve suportar pelo menos 100 eventos ativos simultaneamente.
- O sistema deve suportar pelo menos 10000 inscrições totais.

---

## Requisitos de Domínio

### RD01 - Regras de Negócio Obrigatórias

#### RD01.1 - Pagamento Único por Transferência
- O sistema deve suportar exclusivamente pagamentos por transferência bancária.
- Cada inscrição deve ter apenas um registo de pagamento associado.

#### RD01.2 - Fases de Inscrição Fixas
- Todos os eventos devem ter exatamente 3 fases de inscrição: Early, Late, Durante o Evento.
- As fases são sequenciais e não se sobrepõem.

#### RD01.3 - Tipos de Participante
- O sistema deve suportar exatamente 2 tipos de participante: Estudante e Não Estudante.
- Cada participante tem um tipo único definido no registo.

---

## Rastreabilidade

Cada requisito funcional () pode ser rastreado para um ou mais requisitos de utilizador (RU) correspondentes, conforme documentado na página anterior.

---

## Prioridades

### Prioridade Alta (Essencial para MVP)
- 01, 02, 05, 06, 08.1, RNF03

### Prioridade Média
- 03, 04, 07, 08.2, 08.3, 09, RNF01, RNF02, RNF04

### Prioridade Baixa
- 08.2 (notas adicionais), RNF05, RNF06, RNF07
