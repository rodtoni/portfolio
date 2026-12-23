# PrintDesk — Automação de Pedidos e Estoque (impressão 3D)

**Problema:** transformar uma lista de pedidos em ordens de produção validadas, com orçamento e reserva de material, sem duplicar ordens nem descontar estoque duas vezes quando a importação é repetida — o erro clássico de automação comercial.

**Solução:** aplicação local que importa pedidos (JSON) com simulação antes de aplicar, chave de idempotência com comparação de conteúdo, cálculo monetário em centavos inteiros e pedido + reserva de material na mesma transação. Fila de produção (fila → impressão → concluído), cancelamento na fila devolve o material uma única vez, reposição de estoque, histórico de eventos e exportação CSV da fila.

**Stack:** JavaScript no navegador, Node.js no servidor local, SQLite persistente.

**Resultado / status honesto (dez/2026):**
- v2.1 funcional localmente; 21 testes automatizados passando.
- Validação real do fluxo: simulação não cria nada; primeira importação cria os pedidos; repetição reconhece os existentes e cria zero novos, sem novo desconto de estoque.
- Limites declarados: uso local e individual, sem login, sem backend hospedado e sem integração com impressora. Valores da demo são fictícios.

**Próximos passos:**
- [ ] Relatório periódico da produção
- [ ] Autenticação e implantação hospedada, se virar produto
- [ ] Revisão antes de tornar o repositório público

---
[← Voltar ao portfólio](../README.md)
