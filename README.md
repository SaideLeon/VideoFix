# VideoFix

Aplicação Android nativa (Kotlin + Jetpack Compose) para diagnóstico de ficheiros de vídeo.

## Estado atual

Esta é a estrutura inicial do projeto. A interface de arranque está criada, mas a seleção/análise de vídeos, leitura de duração e FPS, diagnóstico de timestamps e correção/remux de MP4 ainda não foram implementados. Não é ainda uma ferramenta funcional de reparação.

## Compilar localmente

Requisitos: JDK 17, Android SDK e Gradle 8.9.

```bash
gradle --no-daemon :app:assembleDebug
```

O APK de depuração será gerado em `app/build/outputs/apk/debug/app-debug.apk`.

## GitHub Actions

O workflow `.github/workflows/android-apk.yml` compila o APK em pushes para `main`, pull requests para `main`, execução manual e tags `v*`. O APK fica disponível como artefacto da execução. Ao publicar uma tag `v*`, o workflow também anexa o APK à GitHub Release.

O APK gerado é de depuração (debug). Para distribuição de produção/Play Store será necessário configurar assinatura de release com secrets protegidos.
