# Havan Landing Page

Projeto de estudo em equipe que recria, em HTML, CSS e JavaScript puros, a página inicial de uma loja de departamentos (Havan). Cada seção da página tem sua própria pasta numerada, de modo que cada parte possa ser desenvolvida separadamente. É um trabalho educacional, sem relação oficial com a empresa. Está em andamento: apenas o banner principal está implementado.

## Seções

O `index.html` já define os contêineres de todas as seções. Cada pasta numerada contém um arquivo `.css` e um `.js` da respectiva seção:

| Pasta | Seção | Estado |
|---|---|---|
| `01 barra-navegacao` | Barra de navegação | CSS e JS vazios |
| `02 banner` | Banner principal (carrossel de imagens) | Implementada: botões anterior/próximo, indicadores e troca automática |
| `03 filtros` | Filtros | CSS e JS vazios |
| `04 oferta-imperdiveis` | Ofertas imperdíveis | CSS e JS vazios |
| `05 banner oferta` | Banner de oferta | CSS e JS vazios |
| `06 descontos-imperdiveis` | Descontos imperdíveis | CSS e JS vazios |
| `07 recomendados` | Recomendados | CSS e JS vazios |
| `08 nao-perca-vista` | Não perca de vista | CSS e JS vazios |
| `09 footer` | Rodapé | CSS e JS vazios |
| `10 chatbot` | Chatbot | CSS e JS vazios |

Os links para os estilos e scripts das demais seções estão comentados no `index.html` e devem ser habilitados conforme cada parte for desenvolvida. As imagens ficam em `assets/img/`, em subpastas por seção.

## Como executar

Não há dependências nem etapa de build. Abra `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`. Os ícones (Remix Icon) são carregados por CDN, portanto é necessário acesso à internet para exibi-los.

## Tecnologias

HTML5, CSS3 e JavaScript.
