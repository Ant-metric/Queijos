# Laticínios — Fábrica de leite UHT

Landing page estática (HTML, CSS e JavaScript) com animações em GSAP, cenas 3D em Three.js e globo interativo.

## Como rodar

Não há instalação nem build. Os arquivos precisam ser servidos por um servidor local (abrir o `index.html` direto do disco bloqueia os modelos 3D e o globo).

- **VS Code:** instale a extensão *Live Server*, abra esta pasta, clique com o botão direito em `index.html` e escolha **Open with Live Server**.
- **Terminal (Node.js):** `npx serve .`

## Estrutura

```
index.html            página única
assets/
  css/                base.css, pagina.css, motion.css
  js/                 main.js, hero.js, globe.js
  js/vendor/          GSAP e plugins
  img/                imagens, ícones e selos
  video/              vídeos do topo, da fábrica, das embalagens e dos produtos
  models/             modelos 3D das embalagens (.glb)
  data/               mapa-múndi usado pelo globo
```

`main.js`, `hero.js` e `globe.js` são arquivos gerados (minificados). O `main.js` localiza os outros arquivos a partir da própria pasta, então mantenha `js/`, `img/` e `data/` dentro de `assets/`.

## Antes de publicar para um cliente

- [ ] Incluir telefone, e-mail ou formulário na seção de contato. Hoje os botões "Fale conosco" e "Pedir orçamento" apenas levam ao rodapé.
- [ ] Criar as páginas de Privacidade, Termos, Uso de IA e Acessibilidade (os links apontam para o rodapé).
- [ ] Ajustar a sede e a lista de mercados do globo (em `assets/js/globe.js`).
- [ ] Confirmar os números e as certificações exibidos (ISO, HACCP, sem OGM, capacidade, área).
- [ ] Hospedar as fontes localmente ou usar o Google Fonts. Hoje o `assets/css/base.css` as carrega de um CDN externo do Webflow.
- [ ] Confirmar o direito de uso do código, das imagens, dos vídeos e dos modelos 3D.
- [ ] Se for usar analytics, instalar o ID próprio. Nenhum rastreador está ativo.
