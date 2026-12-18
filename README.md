# Smart Gallery — Fase 1, etapas 1 a 3

Módulo Gradle único (`:app`). Kotlin, Compose, Room, Hilt, WorkManager. minSdk 29, targetSdk 35.

## Como compilar
1. Abra a pasta no Android Studio (Koala ou superior, JDK 17). O Gradle 8.9 é baixado pelo `gradle-wrapper.properties`.
   Se faltar o `gradle-wrapper.jar`, rode `gradle wrapper` uma vez ou use *File > Sync*.
2. Testes unitários do motor de movimentação: `./gradlew :app:testDebugUnitTest`
3. APK de depuração: `./gradlew :app:assembleDebug` (saída em `app/build/outputs/apk/debug/`)
4. AAB para a Play Store: crie um keystore, configure `signingConfigs` e rode `./gradlew :app:bundleRelease`.
   **Guarde o keystore e as senhas fora do repositório.**

## Estado atual (honesto)
Este código **ainda não foi compilado nem executado**: o ambiente de geração não tem Android SDK.
Espere pequenos ajustes no primeiro build. Nenhum teste foi executado; nenhum resultado de estabilidade existe ainda.

| Etapa | Conteúdo | Situação |
|---|---|---|
| 1 | Esqueleto, Hilt, tema claro/escuro, manifesto | escrito |
| 2 | Room (mídia, álbuns, operações), scanner MediaStore, permissões, tela de indexação | escrito |
| 3 | `MoveEngine` transacional + `MoveRecoveryWorker` + 6 testes JVM | escrito |

## Fluxo de movimentação (MoveEngine)
`PLANNED → DEST_CREATED → VERIFIED → [AWAITING_REMOVAL] → COMPLETED` (ou `FAILED`).
- Registro no Room antes de tocar no arquivo; cada passo é idempotente.
- Destino criado com `IS_PENDING=1`, copiado, conferido por SHA-256 e só então publicado.
- A origem só é removida a partir de `VERIFIED`. Qualquer falha preserva a origem.
- Android 11+: a remoção de mídia de outros apps exige consentimento (`MediaStore.createDeleteRequest`).
  A operação fica em `AWAITING_REMOVAL` até o usuário aprovar o lote.
- Contadores: `OperationDao.observeCompletedCounts()` considera só `COMPLETED`.

## Limitações conhecidas, a tratar nas próximas etapas
- O diálogo de consentimento (lote no Android 11+, por item no Android 10) ainda não tem UI; vem com a tela de gestos (etapa 4).
  `AndroidMediaStorage.buildBatchRemovalRequest` já gera o `IntentSender`.
- Uma falha entre criar o destino e gravar `destUri` pode deixar um item pendente órfão no MediaStore; o Android o limpa automaticamente depois de alguns dias.
- `destRelativePath` precisa ser `DCIM/…` ou `Pictures/…` (imagens) / `Movies/…` (vídeos), exigência do MediaStore.
- Sem ícone de launcher próprio ainda.
- Trash, histórico com desfazer e testes instrumentados (Room real, dispositivo) ficam para as etapas 6 e seguintes.
