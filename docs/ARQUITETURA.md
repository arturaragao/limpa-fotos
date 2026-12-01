# Arquitetura — Limpar Fotos (literal do CLAUDE.md, 01/12/2026)

## O que é

App Android pessoal e gratuito de Artur para revisar imagens locais. Repositório
público `arturaragao/limpa-fotos`. Kotlin, applicationId
`io.github.arturaragao.limpafotos`, minSdk 30, compile/targetSdk 35.

## Arquitetura

- `PhotoRules.kt`: modelos e regras puras, lotes sem entradas já analisadas,
  filtro de mantidas por id, proteção de identificação pessoal, favoritos e Koda;
  rostos/rótulos humanos excluem fotos comuns, mas não prints/figurinhas/GIFs.
  Categorias, Laplaciano, Hamming, melhor repetida,
  seleção inicial, MB decimais e máquina de progresso do Google Fotos.
- `PhotoScanner.kt`: MediaStore Images (inclui GIF/WebP), permissões completas
  ou parciais, ImageDecoder até 1600 px para rostos e rótulos, 256 px para
  Laplaciano e dHash de 64 bits. ML Kit image-labeling, face-detection:16.1.7
  e text-recognition:16.0.1 latino embarcados, offline. Sempre extrai rostos,
  rótulos (limiar 0,1; índice/confiança) e OCR (somente contagens/flag de identificação persistidas).
  Cache JSON atômico v5 (nome analysis-v3.json) em filesDir por id + DATE_MODIFIED;
  v3/v4 são descartados integralmente, com aviso "Análise refeita para aprender".
  KeptPhotoStore salva ids em kept-photos.json,
  independente do cache; ReviewSessionStore guarda a fila da prévia sem limite do
  Binder. Nenhum arquivo contém fotografias. Favoritos sempre vêm da consulta
  atual, e falhas de análise são tentadas de novo na próxima varredura.
- `Learner.kt`: Kotlin puro, 528 características fixas (16 gerais + 512 rótulos),
  regressão logística L2 1e-3, classes balanceadas, 300 épocas. Mistura modelo/prior
  com n/(n+20); exige pelo menos 3 exemplos de cada classe. Categoria "Pelo seu jeito".
- `TrainingStore.kt`: training.json atômico, até 5000 ids/exemplos mais recentes,
  características preservadas após apagar a foto, serializadas de forma esparsa;
  model.json atômico. LearningEngine vive no processo, retreina em Dispatchers.Default
  após debounce de 1 segundo, publica revisão e reavalia sugestões. Arquivo local
  pending-deletion-training.json conserva características durante a confirmação externa.
- `ScanWorker.kt`: análise em segundo plano via WorkManager, trabalho único `scan`
  com KEEP e serviço em primeiro plano dataSync, notificação de progresso e resultado.
  Cache por foto permite retomar após interrupção; negar notificações não impede análise.
- `CleanViewModel.kt`: observa o worker e reconecta o progresso ao reabrir; leitura
  só do cache em coroutine local. Seleção global por id, mantidas persistentes e fila Google Fotos
  restaurável via SavedStateHandle. Confere MediaStore fora da UI ao retornar;
  ausência com acesso completo ou IS_TRASHED confirma exclusão local. Falha de
  consulta ou ausência sob acesso parcial pede decisão, sem contar exclusão.
  Toda marcação/desmarcação da grade/prévia e exclusão confirmada gera exemplo.
  Modo Ensinar: até 60 já analisadas, 30 incertas + 30 aleatórias, sem pré-seleção;
  Pronto ensina todas, mantém as não marcadas e oferece Mais 60. Fotos escolhidas
  explicitamente para apagar entram nas sugestões mesmo antes do mínimo de classes.
- `MainActivity.kt` / `PhotoAdapter.kt`: chips com contagem/MB, grade reciclada
  nativa com loadThumbnail, seleção pelo ✓, toque abre a prévia. Ação principal
  abre cada content URI no pacote Google Fotos com permissão temporária; Artur
  confirma a lixeira lá. Ao retornar, avança automaticamente se excluída, senão
  oferece Pular/Tentar de novo; progresso N de M, contagem e Encerrar. Sem Google
  Fotos, usa createTrashRequest; lixeira só do celular também é opção secundária.
  A API não confirma exclusão na nuvem: depende da ação escolhida no Google Fotos.
- `PhotoActivity.kt`: tela cheia sem barras, pinça/duplo toque para zoom e arraste
  da imagem ampliada. Deslizar sem zoom navega na mesma categoria. Botão salva
  manter/marcar imediatamente; mantidas são puladas nas próximas navegações.
  GIF/WebP animados quando suportados; sessão local sobrevive à rotação.
- `Background.kt`: widget 1×1 e lembrete periódico de 30 dias sem ML; WorkManager
  pode adiar a execução. Lembrete ignora favoritos e deduplica categorias por id.
- `Updater.kt` / `UpdateVersion.kt`: adaptação do modelo banco-cbr-android,
  API Releases latest deste repo, verificação ao abrir limitada a 1/min e worker
  periódico de 15 min. FileProvider expõe só cache/update. Android confirma instalação.
- `res/xml/network_security_config.xml`: sem HTTP, HTTPS só nos destinos GitHub
  necessários ao atualizador. Diagnósticos externos do SDK ficam bloqueados.
- `.github/workflows/apk.yml`: Java 17, SDK 35, wrapper gerado sem JAR no repo,
  JUnit + lint + assembleRelease; secrets existentes, alias `fotos`, sem fallback
  para debug. Tag v0.1.N / versionName 0.1.N / asset limpa-fotos.apk.
