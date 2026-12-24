<img src="assets/preview.jpg" alt="foto do começo da pagina" />

# Seções Customizadas para Shopify

Quatro seções customizadas e funcionais para Shopify, construídas em uma loja de demonstração de e-commerce (beleza/skincare) para portfólio. O foco do projeto é customização de tema e melhoria de conversão: ajudar o cliente a montar o pedido, ver o produto em uso e comprar sem fricção, principalmente no celular.

## As seções

### 1. Montador de kits (`sections/montador-kit-v4.liquid`)
- Lista de produtos com foto, nome, descrição curta e preço, com botão "+ Adicionar" que vira controle de quantidade (− 1 +)
- **Desconto progressivo:** 2 itens = 5% OFF, 3 itens = 10% OFF, 4 ou mais = 15% OFF
- Barra de progresso ("0/4 itens") e barra-resumo fixa que só aparece quando a seção está na tela (IntersectionObserver)
- Opção de compra única (padrão) ou assinatura mensal com −10% ("Assinatura mensal −10%, cancele quando quiser")
- Subtotal, descontos e total recalculados em tempo real via JavaScript

### 2. Barra flutuante de compra (`sections/sticky-add-to-cart.liquid`)
- Barra fixa na parte inferior da tela com foto, nome, preço, seletor de variante e botão de adicionar ao carrinho
- Aparece ao rolar a página, mantendo o CTA de compra sempre visível

### 3. Imagem interativa com hotspots (`sections/image-hotspots.liquid`)
- Foto de lifestyle com pontos numerados pulsantes sobre os produtos
- Ao clicar em um ponto, abre um card sobre a imagem com nome, descrição, preço e botão "Ver produto" ligando à página do produto

### 4. Benefícios e diferenciais (`sections/benefits-features.liquid`)
- Grade de selos com ícone + título + texto (frete grátis, troca em 30 dias, pagamento seguro, produtos veganos, cruelty free etc.)
- Totalmente editável pelo editor de temas

### Extra: widget de assinatura (`snippets/selling-plans.liquid`)
- Opções de compra na página do produto: "Compra única" (padrão) ou "Assinatura (Economize 10%)", em português

## Tecnologias

- **Shopify Liquid** — seções com schema editável no editor de temas (Online Store 2.0)
- **HTML5 e CSS3** — layout responsivo mobile-first, sem frameworks
- **JavaScript puro** — estado do kit, cálculo de desconto progressivo, barra-resumo com IntersectionObserver e interações dos hotspots

## Como usar em uma loja Shopify

1. No admin da loja, vá em **Loja virtual → Temas → ⋯ → Editar código** (duplique o tema antes, como backup).
2. Copie os arquivos de `sections/` para a pasta `sections/` do tema e o arquivo de `snippets/` para a pasta `snippets/`.
3. Volte ao **editor de temas** e adicione as seções à página desejada ("Montador de Kit", "Barra Flutuante de Compra", "Imagem com Hotspots" e "Benefícios").
4. Configure produtos, textos, imagens e descontos direto no editor — cada seção expõe suas opções pelo schema.

## Sobre o projeto

Projeto de portfólio de desenvolvimento de e-commerce: loja demo com as quatro seções funcionando de ponta a ponta, tema traduzido para português (Brasil) e acabamento revisado (textos, preços unificados e CTAs ligados aos produtos). Soma-se à minha experiência prática com loja própria na Shopify e como seller na Amazon desde 2024.

## Autor

Guilherme Augusto — [GitHub](https://github.com/GuilhermeAugusto78) · [LinkedIn](https://www.linkedin.com/in/guilherme-augusto-xavier-mota-582399265)
