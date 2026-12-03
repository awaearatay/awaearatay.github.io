# FP Embalagens & Ferramentas — site premium

Site estático em um único arquivo (`index.html`), responsivo, pronto para GitHub Pages.

## Publicar no GitHub Pages
1. Crie um repositório público (ex.: `fp-embalagens`).
2. Envie `index.html` e `.nojekyll` para a raiz, na branch `main`.
3. Em **Settings > Pages**, escolha **Deploy from a branch**, `main`, `/ (root)` e salve.

## Configuração (obrigatória antes de divulgar)
No `index.html`, procure `FP_CONFIG` e preencha:

| Campo | O que colocar |
|---|---|
| `whatsapp` | DDI + DDD + número, só dígitos (ex.: `5511999998888`) |
| `email` | E-mail comercial |
| `endereco` | Endereço (opcional; aparece no contato e no rodapé com link do Google Maps) |
| `formEndpoint` | Endereço de um serviço de formulário que aceite arquivos (ex.: Formspree) |

### Sobre o envio de arquivos
O GitHub Pages não recebe arquivos sozinho. Por isso:
- **Com `formEndpoint` preenchido:** o pedido e os arquivos anexados são enviados de verdade para o e-mail cadastrado no serviço.
- **Sem `formEndpoint`:** o site monta o pedido e o cliente envia pelo WhatsApp ou e-mail, anexando os arquivos na conversa.

Como usar o Formspree: crie uma conta em formspree.io, crie um formulário, copie o endereço (`https://formspree.io/f/xxxx`) e cole em `formEndpoint`. Confira no plano do serviço se o envio de arquivos está incluído.

## Antes de publicar como catálogo definitivo
- As ilustrações dos produtos são conceituais: troque por fotos reais quando houver.
- Confirme produtos e textos comerciais.
