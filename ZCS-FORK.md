# zero-crew-studio fork

Este fork existe por **um** motivo: o provider do Instagram do Postiz não repassa
a capa da mídia como `cover_url`, então um Reel só pode ter como capa um frame do
próprio vídeo. Detalhe e evidência: [issue #1572](https://github.com/gitroomhq/postiz-app/issues/1572)
e [PR #1864](https://github.com/gitroomhq/postiz-app/pull/1864) (upstream).

**O fork é temporário por construção.** Quando o PR for mergeado, o VPS volta pra
imagem oficial e este branch morre. Consumidor: `zero-crew-studio` spec 032.

## Branches

| branch | o que é |
|---|---|
| `main` | espelho do upstream, sem nada nosso |
| `pr/instagram-reels-cover-url` | o patch limpo, sobre `upstream/main` — é o que virou o PR |
| `zcs/cover` | **o que roda em produção**: patch + `zcs-build.yml`, sobre a tag que o VPS usa |

Na `zcs/cover` o `.github/workflows/build-containers.yml` do upstream é apagado:
ele dispara em qualquer tag e tentaria publicar em `ghcr.io/gitroomhq`, onde não
temos escrita — falharia em toda build e poluiria o monitoramento. O nosso build
vive num arquivo separado (`zcs-build.yml`) justamente pra rebase nunca conflitar.

## Convenção de tag

`<tag do upstream>-zcs.<n>` — ex.: `v2.21.10-zcs.1`. O push da tag dispara a build,
que publica `ghcr.io/daniambrosio/postiz-app:<tag>` (amd64; o VPS é x86_64).

A build tem dois portões: o patch tem que estar no fonte **antes** de construir, e
tem que estar dentro da imagem **depois**. Rebase que derruba o patch em silêncio
é o modo de falha óbvio aqui, e ele falha barulhento em vez de publicar uma imagem
sem a correção.

## Subir pra uma versão nova do upstream

```bash
git fetch upstream --tags
git rebase --onto <tag-nova> <tag-antiga> zcs/cover   # ex.: --onto v2.23.0 v2.21.10
grep -c cover_url libraries/nestjs-libraries/src/integrations/social/instagram.provider.ts
git rm -q --ignore-unmatch .github/workflows/build-containers.yml   # se o rebase o trouxe de volta
git commit -q --amend --no-edit 2>/dev/null || true
git tag <tag-nova>-zcs.1 && git push origin zcs/cover --force-with-lease --tags
```

Depois, no VPS: trocar o pin em `/opt/infra/apps/postiz/docker-compose.yml`,
`docker compose up -d`, e conferir. O procedimento completo, com rollback, está no
runbook do `vps-ops` (`runbooks/postiz-fork.md`).

Quem avisa que existe versão nova do upstream é o watchdog do `zero-crew-studio`
(`check_postiz_fork`) — não é pra descobrir isso à mão.
