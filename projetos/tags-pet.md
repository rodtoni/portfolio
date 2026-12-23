# Tags Inteligentes Pet (QR Code / NFC)

**Problema:** pet perdido depende de plaquinha com telefone legível e de quem encontra ter iniciativa. Tutor precisa ser avisado rápido, com contexto do animal (foto, idade, raça, vacinação, observações).

**Solução:** tag física com QR Code/NFC que abre o perfil público do pet; área privada do tutor com login; base estruturada em planilha (pets, modelos de mensagem e logs); gerador de tags que renderiza o QR no navegador, sem enviar o conteúdo a serviço externo.

**Stack:** Google Apps Script (Web App), Google Sheets, HTML/CSS/JS, impressão 3D para a tag física.

**Resultado / status honesto (dez/2026):**
- Web App publicado (versão 5) com página de perfil do pet; carregamento de foto confirmado e uso relatado como funcional.
- Gerador de tags criado na planilha: ID da tag → QR/layout → nome do pet.
- Ainda pendente: validação completa do painel do tutor (login válido/inválido), modelo físico da tag impresso e testado, e decisão de arquitetura para escalar (e-mail transacional, autenticação e hospedagem dedicados quando o volume justificar).

**Próximos passos:**
- [ ] Validar fluxo completo tutor/pet com dados fictícios e publicar demo
- [ ] Imprimir e testar a tag física (legibilidade do QR, NFC, resistência)
- [ ] Separar autenticação e e-mail transacional antes de abrir para mais tutores

---
[← Voltar ao portfólio](../README.md)
