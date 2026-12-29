# OvinoGestão — Pacote PWA (Instalável no Notebook e Celular)

## Conteúdo da pasta
- `index.html` — Aplicativo completo OvinoGestão
- `manifest.json` — Configurações de nome, cor e ícones para instalação
- `sw.js` — Service Worker (permite abrir offline e receber atualizações)
- `icon-192.png` e `icon-512.png` — Ícones do aplicativo

## Como publicar em 1 minuto (grátis)
### Opção mais fácil: Netlify Drop
1. Extraia este arquivo `.zip` em uma pasta no seu computador.
2. Acesse **https://app.netlify.com/drop** e faça login gratuito.
3. Arraste a **pasta extraída** para a área indicada no site.
4. O Netlify gera na hora um link `https://...netlify.app` seguro.

*(Você também pode usar **Vercel** ou **GitHub Pages** subindo os mesmos 5 arquivos.)*

## Como instalar nos aparelhos
- **Notebook (Chrome ou Edge):** abra o link gerado → clique no ícone **Instalar** na barra de endereço.
- **Android (Chrome):** abra o link → menu (3 pontinhos) → **Instalar aplicativo** / **Adicionar à tela inicial**.
- **iPhone (Safari):** abra o link → botão **Compartilhar** → **Adicionar à Tela de Início**.

## Como atualizar durante o uso (sem perder seus dados)
- Sempre que ajustarmos alguma função, basta subir os novos arquivos no mesmo projeto do Netlify/Vercel (e, por segurança, baixar um **Backup JSON** antes em *Propriedade & Backup*).
- Os dados ficam salvos na memória do navegador do aparelho, então atualizar o layout ou adicionar funções novas **não apaga seus registros**.
- Para sincronizar automaticamente os mesmos dados entre notebook e celular (e ativar o recebimento de NFs por e-mail), o próximo passo é conectar um banco em nuvem como o **Supabase**.
