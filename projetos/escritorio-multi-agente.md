# Escritório Virtual Multi-Agente com IA

**Problema:** operação pequena acumula papéis demais numa pessoa só: estratégia, financeiro, marketing, atendimento, orçamento e estoque. Assistente genérico de IA não conhece o negócio nem mantém critério entre conversas.

**Solução:** time de agentes de IA com personas calibradas para o negócio (estratégia/CEO, finanças/CFO, marketing/CMO), empacotado como skill reutilizável para recriar o processo em outros negócios, mais automações de back-office em Python: análise geométrica de arquivos 3D para orçamento, monitoramento de vendas com baixa de estoque e geração de títulos/descrições de anúncio — sempre com portão de aprovação humana antes de qualquer ação real.

**Stack:** agentes de IA (personas + skills), Python, APIs de marketplace/mensagens, planilhas/CSV como base operacional, n8n/Make quando o fluxo precisa rodar fora da conversa.

**Resultado / status honesto (dez/2026):**
- Personas e skill criados e salvos; scripts de orçamento/estoque/anúncio criados e testados localmente (sintaxe, lógica de baixa e precificação validadas por script).
- Limites declarados: agente de chat não roda sozinho fora de conversa ativa; autonomia real exigiria serviço sempre ligado, integrações oficiais com credenciais próprias e aprovação antes de publicar preço ou responder cliente. Integrações de marketplace ainda pendentes de autorização.

**Próximos passos:**
- [ ] Demo do fluxo orçamento → proposta com peça fictícia
- [ ] Conectar um canal de vendas com aprovação manual e medir

---
[← Voltar ao portfólio](../README.md)
