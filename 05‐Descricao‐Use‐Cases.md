05-Descricao-Use-Cases

# Descrição Use Cases

## Autenticar
Main actors - Administrador, Operador, Participante
1. Entrar na página de login;
2. Preencher as credenciais de acesso (Email e Password);
3. Clicar em Entrar;
4. O sistema acaba por validar as credenciais inseridas e redireciona o utilizador para a sua área correspondente ao perfil.

## Criar conta
Main actors - Participante
1. Aceder à página de registo;
2. Preencher com os dados pessoais (Nome, Email, Password, Tipo de Participante);
3. Clicar no botão de submissão;
4. O sistema cria a conta e permite o login imediato. 
> 4.1. Email já existente.
> > 4.1.1 O sistema informa que o email já está associado a uma conta.

## Gerir eventos
Main actors - Administrador
1. Efetuar o login;
2. Clicar no botão de gestão de eventos;
3. Clicar em "Criar Novo" ou selecionar um evento existente;
4. Preencher/Editar os campos obrigatórios (Nome, Datas, Local, Capacidade, IBAN);
5. Clicar no botão guardar;
6. O evento fica registado no sistema. 
> 6.1. Datas inválidas.
> > 6.1.1 A data de fim é anterior à data de início. O sistema não deixa guardar.


## Inscrever em eventos
Main actors - Participante
1. Efetuar login;
2. Consultar a lista de eventos disponíveis (Use Case: Consultar Eventos);
3. Selecionar o evento desejado;
4. O sistema apresenta o formulário de inscrição;
5. O Participante seleciona as opções adicionais desejadas (Use Case: Selecionar Opções);
6. O sistema calcula automaticamente o valor total com base na fase de inscrição atual e opções;
7. Clicar no botão de confirmar inscrição;
8. O sistema regista a inscrição e apresenta os dados para pagamento (IBAN e Referência).
> 8.1 Opção obrigatória em falta.
> > 8.1.1 O sistema alerta que deve selecionar as opções obrigatórias antes de prosseguir.
> > 8.1.2Capacidade esgotada.
> > > 8.1.2.1. O evento atingiu o limite de participantes entre o momento da consulta e a submissão.

## Consultar participantes
Main actors - Administrador
1. Efetuar login;
2. Selecionar um evento específico;
3. Clicar no botão de ver inscritos;
4. O sistema lista todos os participantes e os respetivos estados (Inscrição, Pagamento, Check-in).
> 4.1 Lista Vazia.
> > 4.1.1. Ainda não existem inscrições no evento.

## Confirmar pagamento
Main actors - Administrador
1. Efetuar login;
2. Consultar a lista de participantes de um evento;
3. Identificar uma inscrição com estado "Pendente de Pagamento";
4. Verificar a receção da transferência bancária (externo ao sistema);
5. Selecionar a inscrição e clicar em "Confirmar Pagamento";
6. O sistema altera o estado da inscrição para "Paga".


## Check-in
Main actors - Operador
1. Efetuar login no dia do evento;
2. Pesquisar o participante por nome ou email (Use Case: Procurar Participante);
> 2.1. Participante não encontrado
> > 2.1.1. O operador deve verificar os dados de pesquisa.
3. O sistema exibe os dados do participante e confirma que o estado é "Pago";
> 3.1. Pagamento Pendente
> > 3.1.1. O sistema indica que a inscrição não está paga;
> > 3.1.2. O participante efetua pagamento no momento e mostra comprovativo;
> > 3.1.3. O Operador regista o pagamento local (Extend);
> > 3.1.4. O sistema altera o estado para "Pago" e permite prosseguir para o passo 4.
4. Clicar no botão de Check-in;
5. O sistema regista a entrada do participante. Extensions: 3a. Pagamento Pendente (Use Case: Registar Pagamento).
