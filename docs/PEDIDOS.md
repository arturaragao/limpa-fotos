# Pedidos do Artur (texto completo) — Limpar Fotos (literal do CLAUDE.md, 01/12/2026)

## Pedidos do Artur

- Trabalhar só neste projeto e ler apenas os arquivos indicados do modelo
  o clone local `banco-cbr-android`; nunca alterá-lo.
- Não fazer commit/push. Não ler/gravar outros repositórios para esta tarefa.
- Tudo no aparelho, sem fotos na rede, tokens, Firebase ou serviço pago.
- Não apagar imagens diretamente; só lixeira mediante confirmação do Android.
  Mover para a pasta do lote (createWriteRequest + RELATIVE_PATH) autorizado em 25/10/2026.
- Nunca pré-marcar favoritos ou a melhor imagem de um grupo de repetidas.
- Dependências de ML (desde 25/10/2026 as versões play-services-mlkit-*, não embarcadas): image-labeling:17.0.9 e face-detection:16.1.7
  e text-recognition:16.0.1 (latino) embarcadas, mais coroutines/lifecycle se necessários.
  Nenhuma outra dependência nova. Não incluir biblioteca de imagem ou UI.
  Face-detection e text-recognition autorizados em 24/10/2026.
- Sempre sugerir prints (inclusive com rosto), figurinhas, GIFs e documentos/
  contas/papéis (rótulo atual ou pelo menos 80 letras/dígitos reconhecidos).
  Prints/figurinhas/GIFs nunca são excluídos por rosto/rótulo de pessoa.
- Nunca sugerir CNH, RG, passaporte, cartão CPF, carteira de trabalho, título
  eleitoral, certidões ou carteira do CRM. Contas/boletos/recibos/comprovantes podem;
  CPF sozinho num boleto não identifica cartão CPF. Favoritos e Koda (cat) nunca.
- Fotos de câmera com rostos/selfies/pessoas continuam fora da grade e do ensino.
- Aprender sempre com cada decisão no aparelho, offline, sem rede ou serviço pago.
- Arquivos UTF-8 sem BOM; editar com apply_patch. No PowerShell usar
  [IO.File]::WriteAllText se necessário, nunca Set-Content/Out-File.
- Responder em português, até 25 linhas; conclusão com arquivos/riscos até 20 linhas.
