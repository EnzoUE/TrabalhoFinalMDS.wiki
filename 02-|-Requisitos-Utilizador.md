# 02 - Requisitos de Utilizador

## Introdução

Os requisitos de utilizador descrevem os serviços que o sistema deve fornecer e as restrições sob as quais deve operar, para serem compreendidos por todos os stakeholders do projeto.

---

## Autenticação e Contas

**01** - O sistema deve permitir que novos participantes criem conta com os seus dados pessoais (nome, email, password, tipo de participante).

**02** - Todos os utilizadores (Administrador, Participante, Operador) devem conseguir fazer login com email e password.

**03** - O sistema deve permitir fazer logout de forma segura.

---

## Gestão de Eventos (Administrador)

**04** - O Administrador deve poder criar eventos novos indicando: nome, descrição, local, datas, horário, número máximo de participantes, período de inscrições e dados de pagamento (IBAN, referência).

**05** - O Administrador deve poder editar informações de eventos já criados.

**06** - O Administrador deve poder cancelar eventos.

**07** - O Administrador deve poder ver a lista de todos os eventos.

---

## Fases de Inscrição e Preços (Administrador)

**08** - O Administrador deve poder definir 3 fases de inscrição para cada evento (Early, Late, Durante Evento) com datas de início e fim.

**09** - O Administrador deve poder definir preços diferentes para cada fase, separando estudantes e não estudantes.

**10** - O sistema deve mudar automaticamente a fase ativa conforme as datas, sem precisar de intervenção manual.

---

## Opções Adicionais (Administrador)

**11** - O Administrador deve poder criar opções adicionais para eventos (ex: almoço, jantar) indicando nome, preço e se é obrigatória.

**12** - O Administrador deve poder editar ou remover opções adicionais.

---

## Consulta de Eventos (Participante)

**13** - O Participante deve poder ver a lista de eventos disponíveis (com inscrições abertas).

**14** - O Participante deve poder ver os detalhes completos de um evento: descrição, local, datas, preços por fase, opções adicionais e informações de pagamento.

---

## Inscrições (Participante)

**15** - O Participante deve poder inscrever-se num evento escolhendo o tipo (estudante/não estudante) e selecionando opções adicionais.

**16** - O sistema deve calcular automaticamente o preço total com base no tipo de participante, fase atual e opções escolhidas.

**17** - Depois de confirmar a inscrição, o sistema deve mostrar as instruções de pagamento (IBAN, referência, valor).

**18** - O Participante deve poder consultar as suas inscrições e ver o estado de cada uma.

**19** - O Participante deve poder editar a inscrição apenas enquanto estiver "Pendente de Pagamento".

---

## Gestão de Participantes (Administrador)

**20** - O Administrador deve poder ver a lista de todos os inscritos num evento com: tipo, fase, opções escolhidas, valor e estado do pagamento.

**21** - O Administrador deve poder exportar a lista de participantes em PDF (para imprimir) ou CSV/Excel (para editar).

**22** - O sistema deve verificar periodicamente as inscrições pendentes e marcar como "Expirada" se passou do prazo, libertando a vaga.

---

## Gestão de Pagamentos (Administrador)

**23** - O Administrador deve poder confirmar que recebeu uma transferência bancária, marcando a inscrição como "Paga".

**24** - O Administrador deve poder adicionar notas sobre pagamentos (ex: observações sobre a transferência).

**25** - O Administrador deve poder ver o estado de pagamento de todas as inscrições de um evento.

---

## Check-in (Operador)

**26** - O Operador deve poder procurar participantes por nome ou email.

**27** - O Operador deve poder ver os dados de um participante: tipo, fase, opções e estado do pagamento.

**28** - O Operador deve poder registar o check-in apenas se o pagamento já estiver confirmado.

**29** - Em situações excecionais, o Operador deve poder registar pagamento feito no local se o participante mostrar comprovativo da transferência.

---

## Validações Importantes

**30** - O sistema não deve permitir inscrições quando o evento estiver cheio.

**31** - O sistema não deve permitir inscrições fora do período definido.

**32** - O sistema deve garantir que opções obrigatórias são selecionadas durante a inscrição.

**33** - O sistema só deve permitir check-in se o pagamento estiver confirmado (exceto pagamentos no local com comprovativo).

---

## Controlo de Acessos

**34** - Apenas Administradores podem gerir eventos, confirmar pagamentos e exportar listas.

**35** - Apenas Operadores podem fazer check-in e registar pagamentos no local.

**36** - Participantes só podem ver e editar as suas próprias inscrições.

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
