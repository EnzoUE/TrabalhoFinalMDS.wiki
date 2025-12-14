# 01 - Introdução e Decisões de Interpretação

## Visão Geral do Sistema

O Eventastic é um sistema de gestão de eventos que permite:
- Criar e gerir eventos
- Inscrições online de participantes
- Gestão de pagamentos por transferência bancária
- Check-in no dia do evento

## Atores Identificados

### Administrador
Responsável pela gestão dos eventos:
- Definir fases de inscrição e preços
- Confirmar pagamentos
- Consultar listas de participantes
- Funções administrativas variadas

### Participante
Utilizador que consulta eventos e realiza inscrições, podendo:
- Consultar eventos disponíveis
- Inscrever-se em eventos
- Visualizar detalhes da sua inscrição

### Operador
Responsável pelo check-in no dia do evento, podendo:
- Procurar participantes
- Verificar pagamentos
- Registar check-in
- Confirmar pagamentos excepcionais no local

---

## Decisões Tomadas

### Operador como ator separado
O Operador é um ator distinto porque no dia do evento pode ser uma pessoa diferente (ex: staff de receção), permitindo que os Administradores façam outras tarefas.

### Autenticação obrigatória
Todos os utilizadores (incluindo Participantes) precisam de fazer login. O email é usado como username para evitar duplicados.

### Criação de conta antes da inscrição
Os Participantes têm de criar conta antes de se inscreverem. Assim podem reutilizar os dados em vários eventos.

### Edição de inscrições
- Participantes podem editar a inscrição enquanto estiver em "Pendente de Pagamento"
- Depois de paga, só o Administrador pode alterar
- Não é possível cancelar inscrições pagas (evita problemas com reembolsos)

### Fases de inscrição automáticas
As 3 fases (Early, Late, Durante Evento) mudam automaticamente conforme as datas definidas pelo Administrador. O sistema escolhe a fase correta quando o participante se inscreve.

### Sem notificações por email
Para simplificar, não há envio automático de emails. As instruções de pagamento aparecem no ecrã após a inscrição.

### Formato de exportação
Lista de participantes pode ser exportada em PDF (para imprimir) ou CSV/Excel (para trabalhar com os dados).

### Pagamento no local
Em casos excecionais, o Operador pode aceitar pagamento no local se o participante mostrar comprovativo da transferência feita na hora.

---

## Regras Importantes

**RN1:** O preço é calculado automaticamente com base no tipo de participante (Estudante/Não Estudante), fase ativa e opções selecionadas.

**RN2:** Não são permitidas inscrições quando o evento estiver cheio.

**RN3:** Só é possível inscrever dentro do período definido pelo Administrador.

**RN4:** Check-in só pode ser feito se o pagamento estiver confirmado.

**RN5:** Cada inscrição tem um único pagamento por transferência bancária.

**RN6:** Opções marcadas como obrigatórias têm de ser selecionadas.

**RN7:** Inscrições não pagas até ao fim do prazo mudam para estado "Expirada" e libertam a vaga.

---

## Entidades Principais

- Evento
- Inscrição  
- Utilizador (base para Administrador, Participante, Operador)
- FaseInscricao (Early, Late, Durante Evento)
- TipoParticipante (Estudante, Não Estudante)
- OpcaoAdicional
- Pagamento
- CheckIn

---

## Estados da Inscrição

1. **Pendente de Pagamento** - À espera de confirmação
2. **Paga** - Pagamento confirmado pelo Administrador
3. **Check-in Realizado** - Participante já entrou no evento
4. **Expirada** - Prazo de pagamento passou

---

## Pressupostos

- Sistema é backend (sem detalhes de interface)
- Transferências são feitas fora do sistema
- Administrador consulta extrato bancário para confirmar pagamentos
- Um participante pode inscrever-se em vários eventos
- Eventos podem ter várias opções adicionais
- Fases de inscrição não se sobrepõem

---

## Limitações

- Confirmação manual de pagamentos (sem integração bancária)
- Não há reembolsos
- Não há lista de espera
- Sem notificações automáticas
- Só guarda o estado atual (sem histórico completo)

