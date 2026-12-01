# Histórico e estado detalhado — Limpar Fotos (literal do CLAUDE.md, 01/12/2026)

## Estado atual

Versão padrão 0.1.3 / code 3. Nome visível: Limpar Fotos. Análise em segundo plano
com WorkManager em primeiro plano (notificação), reconexão do progresso e cancelamento
com recarga do cache. Permissão de notificações pedida antes da primeira análise no
Android 13+; negar não bloqueia. Relatório e avisos do worker preservados no resumo.
Mantidas persistentes desaparecem de todas as
categorias e lotes; Configurações → Mostrar de novo as que mantive limpa a lista.
Analisar mais já pulava o cache válido e continua assim, com novos testes.
Categorias: prints, documentos/papel (rótulo >= 0,90 ou OCR >= 80 letras/dígitos),
figurinhas (WebP pequeno e quadrado até 512 px ou pasta WhatsApp Stickers), GIFs,
lixo do WhatsApp Images, muito borradas, repetidas e "Pelo seu jeito".
As categorias antigas continuam descritivas; fora das regras obrigatórias,
o limiar é p >= 0,5 (prior 0,5 para WhatsApp, 0,15 para demais, 0,95 obrigatórias).
Comida não sugere. Rostos/rótulos de pessoa >= 0,60 em fotos comuns ficam fora;
prints/figurinhas/GIFs ignoram esses filtros. Identificação pessoal, favoritos e
Koda protegidos sempre. Melhor repetida não é pré-marcada pelo modelo; decisão
explícita do Artur e regras obrigatórias prevalecem. Mantidas não voltam.
Fluxo Google Fotos e prévia em tela cheia implementados; validar em aparelho
confirmação local/nuvem, retorno, pular/repetir, fallback, rotação e acesso parcial.
Detecção não garante encontrar todos os rostos (pequenos, ocultos, perfis e
animações); revisão humana continua necessária. O modelo aumenta o APK e o
custo da análise; OCR aumenta o APK/tempo e pode falhar em texto pequeno,
desfocado, cortado ou em outro alfabeto. Cache antigo será reanalisado em novos lotes.
Ensinar usa até 60 elegíveis ainda sem exemplo; se houver menos, usa as disponíveis.
Resumo mostra "Aprendizado: N exemplos". Pronto salva o lote e aguarda o treino;
marcadas aparecem nas sugestões, demais viram mantidas persistentes.

Lotes configuráveis (padrão 200 salvo em SharedPreferences), continuidade pelo cache e progresso X/Y implementados.
Engrenagem com limite, permissões e versão; resumo visual renovado. Novos testes JVM escritos; execução local bloqueada pelo gradle-wrapper.jar ausente.

Implementação inicial escrita em 24/10/2026. Testes JVM em app/src/test cobrem
Hamming, agrupamento e limites, favoritos, metadados, Laplaciano/limiar, MB e
UpdateVersion. Ambiente informado tem só Java 8 e não tem SDK: o build Android
e os testes Gradle dependem do CI e ainda não foram executados aqui.

Grade em GridView nativa com reciclagem de views, respeitando a proibição de
novas bibliotecas de UI/imagem. Visual usa Theme.Material nativo, cores
claras/escuras e cartões arredondados.

Revisar em aparelho: permissões Android 11/13/14+ (incluindo acesso parcial),
seleção, confirmação/cancelamento/restauração da lixeira, desempenho na primeira
varredura e cache na segunda, falsos positivos, widget e instalação da atualização.
Intervalos de workers são aproximados. Restrição de rede precisa acompanhar
eventuais mudanças nos hosts de download do GitHub.

## Histórico

- 25/10/2026 (lote, APK leve, sem repetidas): ML Kit trocado pelas versões do Google
  Play Services (play-services-mlkit-*; modelos baixados uma vez pelo celular via
  meta-data DEPENDENCIES ica,face,ocr; offline depois) porque o APK de 68 MB deixava a
  atualização lenta. Repetidas desligadas (PhotoRules.SUGGEST_DUPLICATES = false, pedido
  do Artur). Novo botão principal "Apagar N no Google Fotos": createWriteRequest (1
  confirmação) move tudo para Pictures/Apagar - Limpar Fotos/; no Google Fotos ele abre
  a pasta, seleciona tudo e manda para a lixeira (apaga celular + nuvem). Fotos nessa
  pasta não são sugeridas de novo; exemplos de treino confirmam quando somem do
  MediaStore (onResume). Um por um e lixeira só do celular viraram opções secundárias.

- 24/10/2026 (aprendizado offline): adicionados OCR latino embarcado autorizado,
  cache v5 com características completas, identificação pessoal protegida e regras
  fixas para prints/figurinhas/GIFs/documentos. Learner puro com regressão logística,
  histórico atômico de até 5000 exemplos e modelo local; cada decisão da grade,
  prévia ou exclusão confirmada ensina e reavalia. Modo Ensinar (até 60, incertas/
  aleatórias, Pronto/Mais 60), categoria Pelo seu jeito e contador implementados.
  Testes JVM adicionados/ajustados; revisão estática e diff --check. Execução local
  do Gradle bloqueada pelo wrapper JAR ausente; JUnit/build aguardam CI/aparelho.
  Sem mudanças em Updater.kt, ScanWorker.kt ou Background.kt, sem commit/push/rede.

- 24/10/2026 (noite 9): 400 fotos sem nenhuma sugestão. Causa: rótulos de partes do corpo (mão, pele, cabelo, sorriso)
  a 0,40 e qualquer rosto excluíam quase tudo, inclusive prints com avatar. Agora: rótulo de pessoa só os de gente, a 0,60;
  print/figurinha só sai com rosto >= 20% da largura; cache v4 refaz do v3 só as entradas afetadas; mensagem final mostra
  analisadas/sugeridas por categoria/puladas por pessoas. Testes de regressão em PhotoRulesTest.

- 24/10/2026: 0.1.3 / code 3; nome Limpar Fotos, análise em segundo plano com
  WorkManager em primeiro plano (notificação dataSync), progresso reconectável,
  cancelamento e recarga do cache, permissão de notificações antes de analisar.
  Relatório, falhas de leitura e aviso de cache passam pelo outputData do worker.
  Revisão estática e diff --check feitos; compilação local bloqueada pelo wrapper JAR
  ausente. Validar reabertura, cancelamento e permissão negada no aparelho.
  Sem alterações em PhotoRules.kt/PhotoScanner.kt, dependências, commit ou push.
- 24/10/2026: 0.1.2 / code 2; mantidas persistentes e reset, testes de lotes,
  tela cheia com zoom/navegação/seleção, filtros conservadores e remoção de comida,
  face-detection embarcado autorizado, cache v3 e fluxo Google Fotos com progresso,
  verificação no retorno, pular/repetir e fallback confirmado do Android.
  Revisão estática local; JUnit, lint e build aguardam CI (sem SDK/wrapper JAR local).
  Nenhum commit/push nem envio de fotos pela análise.
- 24/10/2026: análise incremental com cache por foto, Configurações e ajustes visuais; sem mudanças de versão, dependências ou commits.
- 24/10/2026: app criado do zero, adaptando build, wrapper, assinatura, workflow,
  atualizador e FileProvider dos arquivos indicados no projeto de referência.
  Nenhum commit ou push realizado.

## Próximo passo
- 24/10/2026 (PC de casa): ramo wip-google-fotos revisado pelo Claude (9 itens do pedido feitos), CI de verificação
  (`verificar.yml`, ramos fora do main, sem publicar) verde, juntado no main → APK 0.3.N.
- Falta testar no celular: Google Fotos abre a foto pelo app com a lixeira dele? Ao voltar, conta como apagada e
  abre a próxima? Pular/Tentar de novo/Encerrar; tela cheia (zoom, deslizar); fotos com pessoas não aparecem;
  mantidas não voltam. Se o Google Fotos abrir a foto sem lixeira, plano B: abrir a foto pelo ID dele não é
  possível pela API, então avaliar "Liberar espaço"/lixeira local + aviso.
