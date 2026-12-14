# PROJECT_MAP — posicionamento-rm (GitHub Pages)

- `index.html` — App **Posicionamento RM** inteiro (HTML+CSS+JS num arquivo). Inclui no fim: assinatura web (`window.APP_CONFIG`, RevenueCat Web Billing + Paddle, bloco "premium web"), layout de computador (`<style id="desk-css">`) e o guia "Fases do contraste" (`<script id="fases-contraste">`).
- `sw.js` — service worker do RM; nome do cache `posrm-<hash>` deve mudar a cada publicação.
- `img/` — imagens de referência dos planos de RM.
- `termos.html`, `privacidade.html`, `reembolso.html`, `suporte.html` — páginas legais do RM.
- `instalar.html`, `manifest.webmanifest`, `icon-*.png`, `fonts/`, `three.min.js` — instalação PWA e recursos.
- `tc/index.html` — App **Posicionamento em TC** inteiro (build único, ~21 MB, imagens reais em base64). Assinatura web no shim `window.PlayBilling` (config `window.CT_WEB`), layout de computador e guia "Fases do contraste".
- `tc/sw.js` — service worker do TC; cache `ptc-<versão>-<n>` deve mudar a cada publicação.
- `tc/*.html` (termos, privacidade, reembolso, suporte, instalar), `tc/loja/`, `tc/icons/` — páginas e recursos do TC.
- Pagamento web em nova aba: `payLink` (Web Purchase Link do RevenueCat, https://pay.rev.cat/...) em `APP_CONFIG` (RM, `index.html`) e `CT_WEB` (TC, `tc/index.html`); placeholder = fluxo antigo.
