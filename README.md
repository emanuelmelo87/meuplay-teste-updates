# MeuPlay Teste — atualizações

Fonte estável do atualizador do **MeuPlay Teste** (app separado de teste,
pacote `br.com.catarinatv.tv.teste`). Não é o MeuPlay de produção.

- `update.json` — versão atual do teste: `versionCode`, `versionName`,
  `url` do APK (release deste repo) e `sha256` do arquivo.
- O app de teste confere este arquivo ao abrir (e no botão
  Ajustes → Diagnóstico do teste → Atualizar o app de teste), baixa o APK
  se o `versionCode` for maior, confere o SHA-256 e abre o instalador do
  Android. A instalação é confirmada na tela da TV.

## Publicar uma versão nova do teste
1. Gerar o APK com `versionCode` maior, mesma chave de teste.
2. Criar release aqui: `gh release create teste-vN MeuPlay-Teste-vN.apk`
3. Atualizar `update.json` (versionCode, versionName, url, sha256) e dar push.
4. Pronto: quem abrir o MeuPlay Teste recebe a versão nova sozinho.
