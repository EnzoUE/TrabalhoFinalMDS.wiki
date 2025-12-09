# 01 - Introdução e Decisões de Interpretação

## Visão Geral do Sistema

O Eventastic é um sistema de gestão de eventos que permite:
- Criar e gerir eventos (conferências, workshops, etc)
- Inscrições online de participantes
- Gestão de pagamentos por transferência bancária
- Check-in no dia do evento

## Atores Identificados

### Administrador
Responsável pela criação e gestão completa dos eventos. Após autenticação, pode:
- Criar, editar e cancelar eventos
- Definir fases de inscrição e preços
- Confirmar pagamentos por transferência bancária
- Consultar e exportar listas de participantes
- Funções administrativas variadas

### Participante
Utilizador que consulta eventos e realiza inscrições. Após criar conta e autenticar-se, pode:
- Consultar eventos disponíveis
- Inscrever-se em eventos
- Visualizar detalhes da sua inscrição

### Operador
Responsável pelo processo de check-in no dia do evento. Pode:
- Procurar participantes
- Verificar estado de pagamento
- Registar check-in
- Confirmar pagamentos excepcionais no local

## Decisões de Interpretação

### D1: Operador como Ator Distinto
**Problema:** O enunciado menciona "operador" no contexto do check-in mas não esclarece se é um ator separado.

**Decisão:** O Operador será modelado como um ator distinto do Administrador, pois pode ser uma pessoa diferente no dia do evento (ex: staff da receção ou voluntário), permitindo aos Administradores realizarem outro tipo de funções.

**Justificação:** Separar responsabilidades facilita a gestão de permissões e reflete melhor a realidade organizacional dos eventos.

---

### D2: Autenticação de Participantes
**Problema:** O enunciado não especifica o método de login.

**Decisão:** Os Participantes precisam de se autenticar no sistema para realizar inscrições.
- Os participantes precisam de se autenticar para realizar inscrições
- O **endereço de email** será utilizado como identificador único (username)
- Evita duplicidade de contas (o sistema valida se o email já existe)

**Justificação:** A autenticação permite que o Participante consulte o histórico das suas inscrições e garante a segurança dos seus dados pessoais.

---

### D3: Registo de Participantes
**Problema:** Não está claro se os Participantes criam conta antes ou durante a inscrição.

**Decisão:** Os Participantes devem criar uma conta no sistema antes de se poderem inscrever nos eventos.

**Justificação:** Este fluxo permite:
- Reutilização de dados pessoais em múltiplas inscrições
- Gestão centralizada das inscrições do utilizador
- Melhor rastreamento e segurança

---

### D4: Edição e Cancelamento de Inscrições
**Problema:** O enunciado não especifica se as inscrições podem ser alteradas após submissão.

**Decisão:** 
- Participantes **podem editar** dados da inscrição apenas enquanto o estado estiver "Pendente Pagamento"
- Após a confirmação do pagamento (estado "Paga"), a edição fica bloqueada para o Participante
- Participantes **NÃO podem cancelar** inscrições depois de as mesmas estarem em estado "Pago"
- Os Administradores têm permissão total para alterarem qualquer inscrição para qualquer estado

**Justificação:** Ao ser possivel editar inscrições enquanto pedido estiver "Pendente" garante que o Administrador não é subcarregado com pedidos de edição. O sistema recalcula o valor automáticamente durante a fase "Pendente" 

---

### D5: Edição e Cancelamento de Eventos
**Problema:** Não está explícito se eventos podem ser alterados ou cancelados.

**Decisão:** 
- Administradores **PODEM editar** eventos existentes
- Administradores **PODEM cancelar** eventos

**Justificação:** É necessário haver flexibilidade para corrigir erros ou adaptar-se a mudanças organizacionais (alteração de local, datas, etc).

---

### D6: Transição de Fases de Inscrição
**Problema:** Não está claro se as fases mudam automaticamente ou manualmente.

**Decisão:** As fases de inscrição (Early, Late, Durante o Evento) mudam **automaticamente** com base nas datas definidas previamente pelo Administrador.

**Justificação:** 
- Reduz trabalho manual e possíveis erros/problemas da parte dos Administradores
- Garante aplicação consistente dos preços corretos
- O sistema calcula automaticamente a fase ativa no momento da inscrição

---

### D7: Sistema de Notificações
**Problema:** O enunciado menciona que participantes "recebem instruções" mas não especifica se são por email.

**Decisão:** O sistema **NÃO** envia notificações automáticas por email por simplificação.

**Justificação:** 
- Simplifica a implementação inicial do sistema
- As instruções de pagamento são apresentadas no ecrã após a inscrição
- O Participante pode consultar a informação a qualquer momento após autenticação (recebe feedback  imediato)

---

### D8: Histórico de Alterações
**Problema:** Não está especificado se o sistema mantém histórico de mudanças de estado.

**Decisão:** O sistema **NÃO** mantém histórico detalhado de alterações de estado das inscrições.

**Justificação:** 
- O enunciado não menciona esta funcionalidade
- Regista-se apenas o estado atual da inscrição
- Informação de pagamento (data, valor, notas) é registada para auditoria

---

### D9: Formatos de Exportação
**Problema:** O enunciado menciona "exportação ou impressão" não especificando a formatação (PDF, CSV, XLSX,...)

**Decisão:** O sistema permite exportar listas de participantes em dois formatos **PDF** e **CSV** ou **EXCEL**.

**Justificação:** 
- PDF - Para documentos prontos a imprimir (lista de validação), garante uma formatação fixa
- CSV/EXCEL - Para ficehiros editáveis, ótimo para filtrar por dados, importação de emails.

---

### D10: Pagamento Excepcional no Local
**Problema:** O enunciado menciona pagamento no local mas não detalha o processo.

**Decisão:** Em casos excecionais:
1. O Participante efetua transferência bancária no momento
2. Apresenta o **comprovativo** da transferência ao Operador
3. O Operador **verifica e regista** o comprovativo no sistema
4. Após confirmação, o Operador regista o check-in
5. O pagamento fica registado como "Pago no Local"

**Justificação:** 
- Permite flexibilidade em situações excecionais
- Mantém o registo de quemautorizou a entrada, permitindo ao Administrador auditar posteriormente os pagamentos recebidos e validados
- O Administrador pode posteriormente confirmar a receção da transferência

---

## Regras de Negócio Identificadas

### RN1: Cálculo Automático de Preços
O sistema deve calcular automaticamente o valor total da inscrição com base em:
- Tipo de participante (Estudante/Não Estudante)
- Fase de inscrição ativa (Early/Late/Durante Evento)
- Opções adicionais selecionadas

### RN2: Validação de Capacidade
O sistema não deve permitir inscrições quando o número máximo de participantes for atingido.

### RN3: Período de Inscrições
As inscrições só são possíveis dentro do período global definido pelo Administrador.

### RN4: Confirmação de Pagamento
O check-in apenas é possível após confirmação do pagamento pelo Administrador.

### RN5: Pagamento Único
Cada inscrição exige um único pagamento por transferência bancária.

### RN6: Opções Obrigatórias
Se uma opção adicional for marcada como obrigatória, todos os participantes devem selecionar a mesma.

### RN7: Caducação Automática e Libertação de Capacidade
O sistema deve verificar de forma periodica as inscrições que se encontram em estado "Pendente de Pagamento" para se caso a data ultrapassar o limite definido, o sistema alterar o estado da inscrição para "Expirada" e ao mesmo tempo aumentar a contagem de vagas disponiveis para o evento em questão.


---

## Conceitos e Entidades Principais

As seguintes entidades foram identificadas para modelação:

- **Evento** - Conferência, workshop, outro tipo de evento
- **Inscrição** - Registo de participação num evento
- **Utilizador** - Entidade base para Administrador, Participante e Operador
- **Administrador** - Gestor de eventos (especialização de Utilizador)
- **Participante** - Pessoa que se inscreve em eventos (especialização de Utilizador)
- **Operador** - Responsável por check-in (especialização de Utilizador)
- **FaseInscricao** - Early, Late ou Durante o Evento
- **TipoParticipante** - Estudante ou Não Estudante
- **OpcaoAdicional** - Almoço, jantar, "coffee-break", etc
- **Pagamento** - Informação da transferência bancária
- **CheckIn** - Registo de entrada no evento

---

## Estados do Sistema

### Estados da Inscrição
1. **Pendente de Pagamento** - Inscrição submetida, aguarda confirmação de transferência
2. **Paga** - Pagamento confirmado pelo Administrador
3. **Check-in Realizado** - Participante registou entrada no evento
4. **Expirada** - O prazo de pagamento foi excedido e uma vaga foi libertada

### Fases de Inscrição
1. **Early** - Inscrição antecipada (preço reduzido)
2. **Late** - Inscrição regular (preço normal/aumentado)
3. **Durante o Evento** - Inscrição no próprio dia (preço especial)

---

## Pressupostos Assumidos

1. O sistema é **apenas para backend** - não há especificação de interface gráfica detalhada
2. A transferência bancária é realizada **fora do sistema** - o sistema apenas regista a confirmação
3. O Administrador tem acesso ao extrato bancário para confirmar transferências
4. Um Participante pode inscrever-se em **múltiplos eventos**
5. Um evento pode ter **múltiplas opções adicionais**
6. As datas das fases de inscrição não se sobrepõem
7. O IBAN e referências de pagamento e afins (como observações) são definidos por evento

---

## Limitações Conhecidas

1. **Sem integração bancária** - Confirmação manual de pagamentos
2. **Sem reembolsos** - Sistema não trata cancelamentos com devolução
3. **Sem lista de espera** - Quando evento atinge capacidade máxima, simplesmente fecha inscrições
4. **Sem notificações** - Participantes devem consultar ativamente o sistema
5. **Sem histórico completo** - Apenas estado atual é mantido

---

## Próximos Passos

Com esta análise completa, estamos preparados para avançar para:
1. **Requisitos de Utilizador** - Descrição de alto nível das funcionalidades
2. **Requisitos de Sistema** - Especificação técnica detalhada
3. **Modelação em UML** - Diagramas de Use Cases e Classes
