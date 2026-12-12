# Larissa Andrade: portfólio

Site de portfólio de convites digitais, sites para eventos e convites impressos. O site é uma página só (`index.html`). Não precisa instalar nada nem fazer build.

## Publicar (GitHub + Netlify)

1. Crie um repositório novo no GitHub (por exemplo, `portfolio-larissa-andrade`) e envie `index.html` e `README.md` com **Add file → Upload files → Commit changes**.
2. No Netlify, vá em **Add new project → Import an existing project → GitHub** e escolha o repositório. Deixe **Build command** e **Publish directory** vazios e clique em **Deploy**.
3. Para trocar o endereço: **Project configuration → Change project name** (por exemplo, `larissa-andrade-convites`).

## Pedidos de orçamento no seu e-mail

O botão **Enviar por e-mail** envia o pedido para o Netlify Forms (formulário `orcamento`). Para receber cada pedido no e-mail:

1. Depois do deploy, abra o projeto no Netlify e vá em **Forms**. Se aparecer **Enable form detection**, ative e faça um novo deploy.
2. Vá em **Project configuration → Notifications → Emails and webhooks → Form submission notifications → Add notification → Email notification**.
3. Coloque `larssabritto@gmail.com`, escolha o formulário `orcamento` e salve.

Os pedidos também ficam em **Forms → orcamento**, e você pode baixar tudo em **Download as CSV**.

## WhatsApp e Instagram

No `index.html`, procure:

```js
const WHATSAPP = "5577998077894";
const INSTAGRAM = "";
```

Coloque o seu usuário do Instagram, sem o @, para o link aparecer no rodapé.

## Depoimentos

A seção de depoimentos está escondida. Para mostrar, procure `id="depoimentos" hidden` no `index.html` e apague a palavra `hidden`.
