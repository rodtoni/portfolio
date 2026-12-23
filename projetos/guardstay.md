# GuardStay — Passagem de Turno Digital

**Problema:** passagem de turno em papel/planilha solta perde informação crítica: quem estava presente, qual material foi conferido e o que ficou pendente para o próximo turno — sem trilha auditável.

**Solução:** Web App de passagem de turno com validação antes do envio (ninguém nomeado fica sem status; nome não localizado bloqueia o fluxo), snapshot do turno salvo antes de gerar o documento, PDF da passagem, registro de presença e de carga de materiais em matriz por turno/data, e bloqueio de reenvio duplicado via histórico.

**Stack:** Google Apps Script (Web App), Google Sheets, Google Drive, HTML/CSS/JS.

**Resultado / status honesto (dez/2026):**
- Sistema em uso interno, com dezenas de versões iteradas a partir do uso real.
- Correções recentes preparadas e parcialmente implantadas: validação de status, ordem segura de gravação (snapshot → validação → PDF → registros) e leitura flexível das abas de destino.
- Limites declarados: versão pública ainda não existe; qualquer demo usará equipe, materiais e turnos fictícios.

**Próximos passos:**
- [ ] Demo anonimizada do fluxo completo de passagem
- [ ] Capturas/GIF com dados fictícios

---
[← Voltar ao portfólio](../README.md)
