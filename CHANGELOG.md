# Versoes publicadas

## 3.0.0 (31) — build corrigido (24/12/2026)
- Versao para Amazon Fire TV Stick: controle remoto e VoiceView, sincronizacao
  remota pela Pousada Virtual, atualizacao do APK pelo servidor/GitHub, listas
  mais rapidas e relay mais estavel.
- `Updater`: recuperacao segura de backup quando o arquivo de atualizacao fica
  parcial/corrompido, validacao do APK restaurado e preservacao do backup.
- `MainActivity`: horario gravado somente apos Activity ativa e dialogo exibido;
  protecao contra callbacks duplicados e anuncio em Activity destruida.
- Testes: suite local 82/82, operacional 79/80 (unica falha: HTTPS externo da
  WebTV), acessibilidade 42/42, reproducao real de audio/video 16/16.
- APK: 115.294 bytes, SHA-256
  `65e36c1479fb243f9e58b1c0b463e1c7fce7e6f205ce5d6399b59bc6329e7cc9`.
- Download: `https://pousadavirtual.com.br/iptv/downloads/iptv-3.0.0.apk` e
  `https://github.com/danielbernardini-pp5ft/IPTV-Releases/releases/download/v3.0.0/iptv-3.0.0.apk`.

## 2.5.6 (29)
- Canais ao vivo que travavam (ex.: BR | NATIONAL GEOGRAPHIC): o relay entrega
  o buffer ao player com 4 s de folga, cobrindo as quedas e reconexoes do
  provedor sem pausar o video; se o tempo do stream saltar, a referencia e
  refeita e o canal nao e freado.
- Quando o audio do canal nao e em portugues (idioma declarado no proprio
  stream, ex.: espanhol), o app avisa "Audio em espanhol." ao iniciar.
- Paises: ESPANA, UK, REP. DOMINICANA e grupos USA passam a ser classificados
  no pais certo.
- APK: `https://pousadavirtual.com.br/iptv/downloads/iptv-2.5.6.apk`.

## 2.5.5 (28)
- Corrige a tela azul com som: o limite de ritmo no envio ao player deixava o
  cache do player baixo e o video pulava/limpava a imagem; o relay volta a
  entregar o buffer ao player como antes.
- APK: `https://pousadavirtual.com.br/iptv/downloads/iptv-2.5.5.apk`.

## 2.5.4 (27)
- Canais ao vivo que davam pausas: o relay nao descarta mais os quadros de video
  com B-frames; descarta so o trecho que o provedor reentrega na reconexao e
  emenda saltos de tempo (PTS/DTS/PCR reescritos).
- (o limite de ritmo no envio ao player foi removido na 2.5.5)
- APK: `https://pousadavirtual.com.br/iptv/downloads/iptv-2.5.4.apk`.

## 2.5.3 (26)
- Canais ao vivo que repetiam trechos de 5 a 10 segundos: o relay descarta o
  bloco repetido que o provedor reenvia na reconexao (video por tempo dos
  quadros, audio pelo conteudo) e entrega so o trecho novo.
- APK: `https://pousadavirtual.com.br/iptv/downloads/iptv-2.5.3.apk`.

## 2.5.2 (25)
- Setas esquerda/direita: esquerda volta um nivel, direita avanca um nivel; em
  sub-menu, esquerda ou direita fecham o sub-menu. As setas nao mudam mais o volume.
- APK: `https://pousadavirtual.com.br/iptv/downloads/iptv-2.5.2.apk`.

## 2.5.1 (24)
- Fala a cada troca: o leitor de telas diz so o nome do canal, uma vez.
- Canais ao vivo: buffer em arquivo (menos memoria) e corte limpo dos pacotes
  na reconexao; audio invalido e descartado para o player nao travar.
- Player: prefere a faixa de audio em portugues quando ha mais de uma.
- APK: `https://pousadavirtual.com.br/iptv/downloads/iptv-2.5.1.apk`.

## 2.5.0 (23)
- Canais ao vivo sem pausas: relay local com buffer em memoria e reconexao
  invisivel quando o provedor encerra a conexao.
- Player: tecla 1 escolhe a faixa de audio e o idioma quando disponivel;
  tecla 2 tenta audio descricao; tecla Info ou zero mostra a ajuda.
- Limite: arquivos MKV nao informam faixas de audio no Android 4.4.

## 2.4.6 (21)
- Favoritos: no player, Menu adiciona/remove o canal com aviso falado; na
  lista, Menu abre a acao certa; tela inicial fala a quantidade de favoritos.
- APK: `https://pousadavirtual.com.br/iptv/downloads/iptv-2.4.6.apk`.

## 2.4.5 (20)
- Canais ao vivo que param depois de alguns segundos: o app reconecta
  sozinho quando o provedor fecha a conexao; o leitor nao repete o nome.
- APK: `https://pousadavirtual.com.br/iptv/downloads/iptv-2.4.5.apk`.

## 2.4.4 (19)
- Corrige a notificacao do painel local: o leitor de telas nao fala mais o
  endereco a cada minuto; avisa so ao iniciar ou quando o endereco muda.
- APK: `https://pousadavirtual.com.br/iptv/downloads/iptv-2.4.4.apk`.

## 2.4.3 (18)
- Canais em "Canais | ..." e filmes em "Filmes | Nacionais" ficam Brasil
  mesmo quando a lista ja tem outros itens com pais; marcacao de titulos
  brasileiros rapida; indice de series tambem em bancos atualizados.
- APK: `https://pousadavirtual.com.br/iptv/downloads/iptv-2.4.3.apk`.

## 2.4.1 (16)
- Corrige o painel local durante importacoes longas (leitura continua
  respondendo) e trata erros internos com resposta 500.
- APK: `https://pousadavirtual.com.br/iptv/downloads/iptv-2.4.1.apk`.

## 2.4 (15)
- Painel de listas na rede local dentro do app, rodando na TV:
  `http://<ip-da-TV>:8080/` (porta 8080 a 8090).
- Removida a sincronizacao com painel externo; o painel e a API foram
  removidos da hospedagem (mantidos `version.json` e APKs).
- APK: `https://pousadavirtual.com.br/iptv/downloads/iptv-2.4.apk`.
- Mesma assinatura das versoes anteriores (atualizacao preserva os dados).

## 2.3 (14)
- Classificacao de listas sem pais nos grupos: canais e grupos brasileiros
  entram em Brasil; grupos "Canais | ..." ficam em Televisao ao vivo; filmes e
  series fora dos grupos Filmes/Series ficam em Filmes (documentarios, shows,
  eventos gravados...).
- APK: `https://pousadavirtual.com.br/iptv/downloads/iptv-2.3.apk`.
- Mesma assinatura das versoes anteriores (atualizacao preserva os dados).

## 2.2 (13)
- Servidor de producao `https://pousadavirtual.com.br/iptv/`.
- Atualizacao remota pelo `version.json` deste repositorio (fallback no servidor).
- APK tambem publicado em `https://pousadavirtual.com.br/iptv/downloads/iptv-2.2.apk`
  (URL usada pelo `version.json`; o download direto do GitHub nao valida no
  Android 4.4).
- Mesma assinatura das versoes anteriores (atualizacao preserva os dados).

## 2.1 (12)
- Substituida pela 2.2. Nao usar: apontava para um subdominio sem DNS ativo.
