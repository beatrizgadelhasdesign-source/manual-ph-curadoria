# Manual da PH — como atualizar o site

**Site no ar:** https://manual-ph-curadoria.vercel.app
**Repositório:** https://github.com/beatrizgadelhasdesign-source/manual-ph-curadoria
**Vercel:** projeto `manual-ph-curadoria` no time `beatrizgadelhasdesign-8213's projects`

## Fluxo de atualização

1. Edite os arquivos nesta pasta (`index.html`, imagens etc.)
2. `git add -A && git commit -m "descrição da mudança"`
3. `git push`
4. A Vercel republica sozinha em ~30 segundos.

O push já funciona sem token: o GitHub CLI foi autorizado na conta
`beatrizgadelhasdesign-source` (device-flow, 2026-07-15) e o token fica
guardado no keyring do Mac. Para revogar esse acesso a qualquer momento:
github.com → Settings → Applications → Authorized OAuth Apps → "GitHub CLI".

⛔ Lembrete: nunca usar a conta `producao-netizen`.
