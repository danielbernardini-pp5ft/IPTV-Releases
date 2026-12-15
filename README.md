# IPTV-Releases

Distribuicao publica do aplicativo **IPTV** para a TV Realtek (Android 4.4.2,
API 19). Contem apenas os artefatos de distribuicao; o codigo-fonte fica no
repositorio privado `IPTV-Android`.

## Arquivos

- `version.json` — versao atual lida pelo aplicativo:
  `version`, `versionCode`, `url` (HTTPS do APK; atualmente no servidor de
  producao, com copia na Release), `size`, `sha256`, `minSdk`, `changelog`,
  `published`.
- Cada versao e publicada em **Releases** com o APK `iptv-<versao>.apk`.
- `CHANGELOG.md` — historico.

## Instalacao

Baixe o APK da Release mais recente ou de
`https://pousadavirtual.com.br/iptv/downloads/iptv-<versao>.apk` e instale na TV.
O aplicativo instalado confere `sha256`, tamanho e assinatura antes de instalar
uma atualizacao. O Android 4.4 nao valida o certificado de `github.com`, por
isso o `url` do `version.json` aponta para o servidor de producao.
