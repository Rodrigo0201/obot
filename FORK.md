# Fork Contrail MCP

Fork pessoal de [obot-platform/obot](https://github.com/obot-platform/obot), mantido com o mínimo de divergência para receber todas as atualizações do upstream.

## Atualizar a partir do upstream

```bash
git fetch upstream
git merge upstream/main
docker compose up -d --build
```

`git config rerere.enabled true` está ativo neste clone. Se um conflito se repetir, o Git reaplica a resolução anterior.

Depois de cada merge, confira se as alterações abaixo continuam no lugar.

## Alterações do fork

| Arquivo | O que muda | Por quê |
|---|---|---|
| `docker-compose.yml`, `.env.example` | Arquivos só do fork: nginx-proxy, `postgres-prod`, telemetria (`OBOT_SERVER_PRODUCT_ANALYTICS_MODE=off`) e update check desligados | Deploy da Contrail. **Não usar `OBOT_SERVER_AIRGAP`**: ele desativa a licença Community online, que libera o login pelo Microsoft Entra. |
| `pkg/gateway/client/client.go` | `DefaultUserLimit` e `DefaultDeviceLimit` = `1_000_000` (upstream: `100`) | Tira o limite de usuários e dispositivos da edição community. Os banners de limite somem sozinhos. |
| `ui/user/src/app.html` | `<script>` que troca "Obot" por "Contrail MCP" no título da aba | Um ponto só, em vez de editar cerca de 36 páginas com `Obot \| …`. |
| `ui/user/messages/en.json` | `login_welcome` e `login_local_heading` com "Contrail MCP" | Nome na tela de login. |
| `ui/user/static/favicon*`, `apple-touch-icon.png`, `android-chrome-*.png` | Ícone da Contrail | Favicon. Gerado a partir de `branding/contrail-icone.svg`. |
| `branding/` | Logos oficiais (SVG) | Para enviar em Admin → Platform → Branding. |

## Configurado pela interface (fica no banco, não no git)

Admin → Platform → Branding:

- **Logos.** Envie `branding/contrail-logo.svg` como logo padrão e `branding/contrail-logo-negativo.svg` como logo para o modo escuro. Use `branding/contrail-icone.svg` como ícone.
- **Cores.** Primária `#007351` (Verde Escuro), secundária `#76B82A` (Verde Claro), texto `#575757`.
- **Fonte.** Montserrat ou Open Sans.

## Fora de escopo

- **Provedores de login enterprise (Entra, Okta etc.).** Vêm da imagem proprietária `enterprise-providers` e são liberados pela licença Community gratuita, validada online.
- **Demais textos com "Obot".** Menus e ajuda, cerca de 800 linhas em i18n, ficam como estão para não conflitar com o upstream.
