# Gestão de Pendências em Projetos de TI

Sistema de gestão de pendências baseado no método das 3 camadas (Moldura, Fila,
Ritos). É um app **estático de página única** — todo o HTML, CSS e JavaScript
estão em `index.html`, sem back-end e sem build step.

## ⚠️ Antes de publicar, leia isto

- **A tela de login é só uma barreira simples no navegador, não é segurança de
  verdade.** O usuário e a senha ficam escritos no próprio código-fonte
  (`index.html`). Qualquer pessoa com acesso ao repositório — inclusive um
  repositório público no GitHub — consegue ler as credenciais. Serve para
  evitar acesso casual de quem não tem o link, não para proteger dados
  sigilosos. Se o repositório for público, considere torná-lo **privado** no
  GitHub.
- **Os dados ficam no navegador de quem usa (localStorage), não em um
  servidor.** Isso significa: (1) não há um banco de dados compartilhado —
  cada pessoa que abre o link tem sua própria cópia dos dados; (2) limpar o
  cache/dados do navegador apaga tudo; (3) não há sincronização entre
  computadores ou entre pessoas diferentes. Para isso mudar, seria necessário
  adicionar um back-end — fora do escopo deste projeto por enquanto.
- Para trocar o usuário/senha, edite as constantes `AUTH_USER` e `AUTH_PASS`
  perto do fim do `index.html` (busque por `AUTH_USER`) antes de publicar.

## Rodar localmente

Não precisa de instalação nem build. Basta abrir o arquivo:

```bash
open index.html        # macOS
# ou clique duas vezes no arquivo no Windows/Linux
```

Se preferir servir por HTTP (recomendado, alguns recursos do navegador se
comportam melhor com `http://` do que com `file://`):

```bash
npx serve .
# ou
python3 -m http.server 8000
```

## Publicar no GitHub

```bash
cd caminho/para/esta/pasta
git init
git add .
git commit -m "Sistema de gestão de pendências"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/NOME-DO-REPO.git
git push -u origin main
```

Se os dados/credenciais forem sensíveis, crie o repositório como **privado**
ao invés de público (opção disponível na hora de criar o repo no GitHub).

## Deploy no Vercel

**Opção 1 — pelo painel do Vercel (mais simples):**
1. Acesse [vercel.com](https://vercel.com) e faça login (dá pra usar a conta do GitHub).
2. Clique em **Add New → Project**.
3. Selecione o repositório que você acabou de subir para o GitHub.
4. Em "Framework Preset", deixe como **Other** (é um site estático, sem build).
5. Não é necessário configurar `Build Command` nem `Output Directory` — o
   arquivo `vercel.json` incluído já resolve isso.
6. Clique em **Deploy**. Em menos de um minuto o link estará no ar.

**Opção 2 — pela linha de comando (Vercel CLI):**
```bash
npm install -g vercel
cd caminho/para/esta/pasta
vercel login
vercel --prod
```

Depois do primeiro deploy, qualquer novo `git push` para a branch principal
gera um novo deploy automático (se o projeto estiver conectado ao GitHub pelo
painel do Vercel).

## Estrutura

```
.
├── index.html      # aplicação inteira (HTML + CSS + JS)
├── vercel.json      # configuração mínima de deploy estático
├── .gitignore
└── README.md
```
