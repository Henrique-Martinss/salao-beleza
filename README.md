# Studio Hair & Beauty — Salão de Beleza & Barber Shop

Landing page estática de um salão de beleza fictício (com serviços de barbearia), criada como projeto de estudo e prática de front-end.

> Os dados do site (nome do salão, telefones, endereço, preços e estatísticas como "+15.000 clientes") são fictícios e ilustrativos. Não há nenhum salão real por trás desta página.

## O que a página tem

- **Hero** em tela cheia com imagem de fundo, chamada para agendamento e estatísticas
- **Sobre** o salão, com 3 diferenciais (profissionais especializados, produtos premium, ambiente sofisticado)
- **Galeria** com 5 fotos do espaço e dos trabalhos
- **Serviços** — 6 cards: Cortes de Cabelo, Coloração & Luzes, Tratamentos Capilares, Manicure & Pedicure, Maquiagem Profissional e Depilação
- **Benefícios** — 6 itens
- **Destaques** — 3 cards de trabalhos (transformação completa, coloração premium, cabelos revitalizados)
- **Depoimentos** — 4 depoimentos de clientes
- **FAQ** — 7 perguntas e respostas em acordeão
- **Contato** — endereço, telefone e botão de WhatsApp (o número usado é um placeholder)

## Tecnologias

- HTML5 semântico
- CSS3 puro (sem frameworks), com 3 breakpoints responsivos (`@media`)
- JavaScript puro (sem bibliotecas), com:
  - menu mobile (hambúrguer)
  - rolagem suave para as âncoras, descontando a altura do header fixo
  - acordeão do FAQ
  - efeito de sombra no header ao rolar a página
  - animações de entrada dos cards com `IntersectionObserver`
- Imagens externas do Unsplash (não há arquivos de imagem no repositório)

Não há back-end, build nem dependências: o site é 100% estático. Também não há formulário de contato — o contato é feito pelos links de WhatsApp e telefone exibidos na página.

## Estrutura

```
salao-beleza/
├── index.html   # toda a estrutura da página
├── style.css    # toda a estilização
└── script.js    # interações (menu, FAQ, animações)
```

## Como rodar localmente

Basta abrir o arquivo `index.html` no navegador.

Ou, se preferir um servidor local simples:

```bash
python3 -m http.server 8000
```

E acessar `http://localhost:8000`.

## Demonstração

Acesse a versão publicada no GitHub Pages:

https://henrique-martinss.github.io/salao-beleza/
