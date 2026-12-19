# App Bancário — Reprodução acadêmica (PWA)

Projeto de estudo de **front-end**: reproduzir com fidelidade a interface de um
app bancário mobile. É um **app fictício**, **sem backend**, que **não valida,
não envia** nenhum dado e **nunca guarda dados de login** — sem vínculo com qualquer instituição
financeira real. A marca usada ("Átria") é inventada só para o estudo.

## Telas

- **Login** (`#loginScreen`) — agência/conta, senha (com mostrar/ocultar),
  biometria e "esqueci minha senha". É **inerte**: ao "Entrar" apenas troca de
  tela; os campos são limpos e nada do login é persistido (sem cookies).
- **Início** (tela principal) — saldo (editável em Perfil → Modo demonstração e guardado só neste aparelho, no `localStorage`, chave `appBancario.saldo`), assistente BIA, favoritos (Pix,
  transferências, pagamentos, cartões, empréstimos, investimentos, Open Finance),
  ofertas e navegação inferior (Início, Chat, Shop, Perfil, Serviços), com bottom
  sheets demonstrativos. Sair volta para o login.

## PWA

- `manifest.webmanifest` — nome, cores, `display: standalone`, ícones.
- `sw.js` — service worker com cache do *app shell* (abre **offline** após a 1ª
  visita). Nenhuma requisição sai para servidores externos além das fontes.
- `icons/` — ícones 192/512 + maskable + apple-touch (marca genérica de estudo).
- Meta tags de tela cheia para iOS/Android.

### Instalar / testar
Um service worker só funciona sob `http(s)` (não em `file://`). Sirva a pasta:

```bash
python3 -m http.server 8000
# abra http://localhost:8000 e use "Instalar app" / "Adicionar à tela inicial"
```

Em produção, publique a pasta em qualquer host estático com HTTPS
(GitHub Pages, Netlify, etc.) e a opção de instalação aparece no navegador.

## Estrutura

- `index.html` — app completo (HTML + CSS + JS, tela de login + principal).
- `manifest.webmanifest`, `sw.js`, `icons/` — PWA.
- `Main.dc.html`, `support.js`, `vendor/` — mockup de referência original
  (Design Component), mantido como base de valores de design. Não é usado pelo PWA.
