# 03 - Requisitos de Sistema

Os requisitos de sistema descrevem de forma mais técnica o que o sistema precisa de implementar.

---

## Requisitos Funcionais

### Autenticação e Utilizadores

**01** - Registo: capturar nome, gerar um ID único por utilizador, email (único), password (min 8 chars), tipo participante, contacto. Validar formato email e encriptar password.

**02** - Login: validar email e password, criar sessão, identificar tipo de utilizador e carregar permissões.

**03** - Logout: terminar sessão e limpar dados da sessão.

---

### Eventos (Administrador)

**04** - Criar evento com: nome (max 200 chars), descrição, local (max 300 chars), datas início/fim, capacidade máxima (inteiro positivo), período inscrições, IBAN, referência, criação de um ID único por evento.

**05** - Validar que data fim > data início e período inscrições está antes do evento.

**06** - Editar qualquer campo do evento com as mesmas validações.

**07** - Marcar evento como "Cancelado" (manter na BD, bloquear novas inscrições).

**08** - Listar todos os eventos com filtros por estado e data.

---

### Fases de Inscrição

**09** - Definir 3 fases (Early, Late, Durante Evento) cada uma com: data início, data fim, preço estudante, preço não-estudante.

**10** - Validar que fases não se sobrepõem e estão dentro do período de inscrições.

**11** - Calcular automaticamente qual fase está ativa comparando data/hora atual com datas definidas.

---

### Opções Adicionais

**12** - Criar opção com: nome (max 100 chars), descrição (max 500 chars), preço (≥0), tipo (Opcional/Obrigatória).

**13** - Editar ou remover opções. Se houver inscrições associadas, marcar como "Inativa" em vez de apagar.

---

### Consulta de Eventos (Participante)

**14** - Listar apenas eventos ativos, com inscrições abertas e capacidade disponível. Ordenar por data (mais próximos primeiro).

**15** - Mostrar detalhes completos: info do evento, vagas disponíveis, fase atual, preços, opções e dados de pagamento.

---

### Inscrição

**16** - Criar inscrição registando: ID participante, ID evento, tipo participante, fase ativa, data/hora, estado "Pendente de Pagamento".

**17** - Validar: não permitir duplicados, verificar capacidade, verificar período ativo.

**18** - Validar que todas as opções obrigatórias foram selecionadas.

**19** - Calcular valor total = preço base (fase + tipo) + soma das opções selecionadas.

**20** - Após inscrição, mostrar: número inscrição, valor, IBAN, referência, prazo pagamento.

**21** - Permitir editar inscrição (incluindo opções) apenas se estado for "Pendente". Recalcular valor automaticamente.

**22** - Listar inscrições do participante com: evento, valor, estado, opções, data.

---

### Gestão de Inscrições (Administrador)

**23** - Listar todas as inscrições de um evento com: dados participante, tipo, fase, opções, valor, estado. Permitir filtrar e ordenar.

**24** - Exportar para PDF: cabeçalho evento, tabela participantes (só "Paga" ou "Check-in"), totais.

**25** - Exportar para CSV/Excel com todos os dados para manipulação.

**26** - Sistema verifica periodicamente inscrições "Pendentes" e muda para "Expirada" se passou prazo, libertando vaga.

---

### Pagamentos

**27** - Confirmar pagamento: registar data confirmação, valor, método "Transferência", observações, ID admin. Mudar estado para "Paga".

**28** - Adicionar/editar notas sobre pagamento (max 1000 chars).

**29** - Listar inscrições pendentes e calcular valor total pendente.

---

### Check-in (Operador)

**30** - Procurar participante por nome (parcial) ou email (exato) num evento específico.

**31** - Mostrar detalhes do participante: dados pessoais, tipo, fase, opções, estado pagamento, estado check-in.

**32** - Registar check-in: validar que está pago, registar data/hora e ID operador, mudar estado para "Check-in Realizado". Não permitir duplicados.

**33** - Pagamento no local: marcar método "No Local", adicionar nota "Comprovativo apresentado ao Operador [Nome]", mudar para "Paga", permitir check-in imediato.

---

## Requisitos Não-Funcionais

**01** - Interface simples e clara. Mensagens de erro compreensíveis.

**02** - Consultas em <2s, operações de escrita em <3s, cálculo preços <500ms.

**03** - Passwords encriptadas (bcrypt ou SHA-256), nunca mostrar em texto.

**04** - Validar permissões em todas as operações. Registar tentativas de acesso não autorizado.

**05** - Sessões seguras com tokens, expirar após 30min inatividade.

**06** - Operações críticas (pagamento, check-in) devem ser transacionais.

**07** - Código orientado a objetos, modular e documentado.

**08** - Base de dados relacional com esquema documentado.

---

## Regras de Negócio

**01** - Apenas transferência bancária. Uma inscrição = um pagamento.

**02** - Todos os eventos têm exatamente 3 fases sequenciais (Early, Late, Durante).

**03** - Apenas 2 tipos de participante: Estudante e Não Estudante.

---

## Capacidades Mínimas

- 1000 utilizadores registados
- 100 eventos ativos simultâneos
- 10000 inscrições totais
