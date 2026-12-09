# HEP-PPT

Central: https://hep-remote.hesmeraldopgpt.chatgpt.site/

## Instruções ao ChatGPT (modo Chat)
1. Leia manifest.json e templates/hep.html. Para editar, leia o HTML existente e seu SHA.
2. Crie HTML autocontido em apresentacoes/<especialidade>/<slug>.html, usando o modelo HEP: mantenha CSS, script, IDs, player, cronômetro, notas, editor e controle remoto. Substitua somente título, slides dentro de #deck, notas e referências. Cada section.slide precisa de data-title, data-time, aside.notes e footer.footer. Use fontes oficiais verificadas e texto editável. Não inclua dados de pacientes, credenciais ou tokens.
3. Faça commit do HTML primeiro. Atualize manifest.json na main usando o SHA atual, preservando os itens existentes. Campos: id estável, title, specialty, path, commit (SHA de 40 caracteres do commit que publicou o HTML), version (incrementar em TODA edição), updated (YYYY-MM-DD). Não altere IDs existentes. Para nova apresentação adicione uma entrada. Não publique rascunhos sem autorização.
4. A central consulta o manifesto automaticamente (a cada minuto, sujeito às cotas/cache do GitHub); não precisa republicar o site. Abra/recarregue a biblioteca e confira a versão. Histórico: commits do GitHub. Para reverter, restaure o HTML de um commit anterior e incremente a versão do manifesto.
5. Alterações realizadas no editor da central são salvas como cópias privadas; para publicar, exporte o HTML e peça ao Chat atualizar o arquivo e manifesto. Não substitua alterações do GitHub silenciosamente.

Repositório público: apenas material didático autorizado. Nunca publique senhas, hashes de login, tokens, backups privados ou dados clínicos identificáveis. A plataforma e suas credenciais ficam separadas. Use Work somente para manutenção estrutural.
