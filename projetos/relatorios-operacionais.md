# Relatórios Operacionais Automatizados

**Problema:** indicador operacional coletado na mão chega tarde e errado: planilha copiada, fórmula que quebra quando o contador reinicia, aviso que depende de alguém lembrar de mandar.

**Solução:** camada de automação sobre planilhas operacionais — modelo genérico de controle de rotinas (planos e matrizes semanais por área, resumos, pendências e dashboard), dashboards de cobertura/pendências, geração automática de documentos de registro e notificações por webhook/agenda, com fórmulas defensivas (ex.: consumo calculado tratando reinício de contador, sem célula negativa).

**Stack:** Google Sheets, Google Apps Script, webhooks, HTML/JavaScript para painéis.

**Resultado / status honesto (dez/2026):**
- Modelo genérico de rotinas validado em planilha de exemplo: estrutura completa com fórmulas e validações recalculando corretamente.
- Automações de relatório e notificação em uso interno, iteradas a partir de operação real.
- Limites declarados: exemplos públicos usam dados fictícios; nenhum indicador de operação real é exposto.

**Próximos passos:**
- [ ] Publicar o modelo genérico de rotinas como template demonstrável
- [ ] Demo de dashboard com dados sintéticos

---
[← Voltar ao portfólio](../README.md)
