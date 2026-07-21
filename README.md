# GB DETAIL — Sistema de Agendamento

Sistema completo de agendamento para a GB DETAIL.

## Incluído
- Design azul e preto.
- Serviços solicitados.
- Agenda de segunda a sábado.
- Horários das 08:00 às 16:00 para agendamento, dentro do atendimento até 17:00.
- Formas de pagamento: Pix, Cartão e Dinheiro.
- Limite real de 2 agendamentos no mesmo dia e horário.
- Banco SQLite para guardar os agendamentos.
- Ao concluir, gera uma mensagem de WhatsApp para o número configurado da GB DETAIL com data e horário do agendamento.

## Rodar no computador

1. Instale Node.js.
2. Abra o terminal dentro desta pasta.
3. Execute:

```bash
npm install
npm start
```

4. Abra `http://localhost:3000`.

## Publicação
O projeto precisa ser publicado em um servidor Node.js com armazenamento persistente para manter o banco SQLite e o limite de 2 agendamentos funcionando entre todos os clientes.

O número de WhatsApp já está configurado no `server.js`.
