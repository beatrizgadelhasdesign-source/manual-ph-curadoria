# Como publicar o manual da PH (GitHub + Vercel)

O site já está pronto e commitado neste repositório local. Faltam dois passos que dependem da sua conta.

## 1. Criar o repositório no GitHub

1. Entre em [github.com/new](https://github.com/new) logada como **beatrizgadelhasdesign-source**
2. Nome do repositório: `manual-ph-curadoria`
3. Visibilidade: **Public** (necessário para o plano Hobby da Vercel) — pode ser Private se preferir, também funciona
4. **NÃO** marque "Add a README" (o repo local já tem)
5. Clique em **Create repository**

## 2. Enviar os arquivos (push)

Precisa de um token temporário (igual fizemos no portfólio):

1. Vá em [github.com/settings/tokens/new](https://github.com/settings/tokens/new)
2. Note: `push manual ph` · Expiration: **7 days** · Escopo: marque **repo**
3. Clique em **Generate token** e copie o token (começa com `ghp_`)
4. Cole o token aqui no chat que eu faço o push (e depois você revoga o token em github.com/settings/tokens)

## 3. Conectar à Vercel

1. Entre em [vercel.com/new](https://vercel.com/new) com a sua conta
2. Em "Import Git Repository", escolha `beatrizgadelhasdesign-source/manual-ph-curadoria`
3. Não mude nenhuma configuração (é site estático, sem build) → **Deploy**
4. O link final fica algo como `https://manual-ph-curadoria.vercel.app`

Depois disso, qualquer atualização é só editar aqui, fazer push na `main`, e a Vercel republica sozinha.

⛔ Lembrete: nunca usar a conta `producao-netizen`.
