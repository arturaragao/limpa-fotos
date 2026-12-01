# Limpar Fotos

App Android pessoal e gratuito do Artur para revisar imagens locais e mandar o lixo para a lixeira. Repo PÚBLICO `arturaragao/limpa-fotos` (só código; nada de fotos ou dados pessoais). Kotlin, applicationId `io.github.arturaragao.limpafotos`, minSdk 30, compile/targetSdk 35.
Estado: versão padrão 0.1.3 no gradle, mas o CI publica APK por tag (última v0.3.8, asset `limpa-fotos.apk`); atualizador interno baixa do Releases. Pendente: testar no celular o fluxo Google Fotos (lixeira, retorno, pular/repetir, tela cheia).

## Estrutura (app/src/main)
- `PhotoRules.kt` regras puras · `PhotoScanner.kt` MediaStore + ML Kit offline (rótulos, rostos, OCR) + cache JSON · `Learner.kt`/`TrainingStore.kt` aprendizado local (regressão logística) · `ScanWorker.kt` análise em segundo plano · `CleanViewModel.kt` · `MainActivity.kt`/`PhotoAdapter.kt` grade · `PhotoActivity.kt` tela cheia · `Background.kt` widget/lembrete · `Updater.kt`/`UpdateVersion.kt` atualizador · testes JVM em `app/src/test`.
- `.github/workflows/apk.yml` (Java 17, SDK 35, JUnit + lint + assembleRelease, tag v0.N.N) e `verificar.yml` (ramos fora da main, sem publicar).

## Comandos
- Sem SDK/wrapper JAR local: build e testes Gradle rodam só no CI (push em ramo → `verificar.yml`; main → APK). Não dá para compilar no PC.

## Regras do Artur
- Tudo no aparelho: sem fotos na rede, tokens, Firebase ou serviço pago. Nenhuma dependência nova além das autorizadas (ML Kit image-labeling, face-detection, text-recognition via play-services-mlkit-*); sem biblioteca de imagem/UI.
- Nunca apagar direto: só lixeira com confirmação do Android (mover para pasta do lote via createWriteRequest autorizado 25/10/2026). Nunca pré-marcar favoritos nem a melhor de repetidas (repetidas desligadas).
- Sempre sugerir prints, figurinhas, GIFs e documentos/contas/papéis; nunca sugerir CNH, RG, passaporte, cartão CPF, carteira de trabalho, título, certidões, CRM; favoritos e Koda (cat) nunca. Fotos de câmera com pessoas ficam fora da grade e do ensino.
- Aprender com cada decisão, offline. UTF-8 sem BOM. Respostas em português, curtas.

## Armadilhas ativas
- Rótulos de partes do corpo a 0,40 excluíam quase tudo (400 fotos sem sugestão): rótulo de pessoa só a 0,60 e print/figurinha só sai com rosto >= 20% da largura.
- Cache de análise v5 (analysis-v3.json): versões antigas são descartadas com aviso; mudar características exige novo cache/versão.
- A API não confirma exclusão na nuvem: depende da ação do usuário no Google Fotos. Allowlist de rede do atualizador só GitHub: mudança nos hosts de download quebra a atualização.
- APK com ML Kit embarcado ficou com 68 MB (lento); por isso as versões play-services-mlkit-* (modelos baixados 1x).

## Abrir sob demanda
- `docs/ARQUITETURA.md` — descrição módulo a módulo (abrir antes de mexer em qualquer .kt).
- `docs/PEDIDOS.md` — texto completo dos pedidos/limites do Artur (abrir ao mudar regras de sugestão ou dependências).
- `docs/HISTORICO.md` — estado detalhado, histórico por data e próximo passo (abrir para entender por que algo é assim).
