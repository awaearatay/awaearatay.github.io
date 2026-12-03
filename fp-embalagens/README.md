# FP Embalagens & Ferramentas — site

Site estático responsivo, pronto para GitHub Pages.

Publicado em: https://awaearatay.github.io/fp-embalagens/

## Arquivos
- `index.html` — o site completo (estilos, scripts e ilustrações embutidos)
- `assets/` — logos (versão normal e clara), símbolo FP, ícones e `og.jpg` (imagem de prévia ao compartilhar o link)

## Configuração
No `index.html`, procure `FP_CONFIG`:

| Campo | Situação |
|---|---|
| `whatsapp` | `5521964660980` (já configurado) |
| `email` | vazio — preencha para mostrar o e-mail no site |
| `endereco` | vazio — opcional, aparece no contato e no rodapé com link do Google Maps |
| `formEndpoint` | vazio — preencha com um serviço de formulário (ex.: Formspree) para receber os arquivos por e-mail |

O número do WhatsApp aparece formatado em todo o site automaticamente a partir desse campo.

## Como o orçamento chega
- **Sem `formEndpoint` (atual):** o cliente preenche os 3 passos e toca em "Enviar pedido pelo WhatsApp". A mensagem já vai pronta; os arquivos selecionados são listados e o cliente os anexa na conversa.
- **Com `formEndpoint`:** os dados e os arquivos são enviados de verdade para o e-mail do serviço, e o botão do WhatsApp continua disponível.

## Antes de divulgar como catálogo definitivo
- As ilustrações são conceituais: troque por fotos reais quando houver.
- Confirme produtos e textos comerciais.
