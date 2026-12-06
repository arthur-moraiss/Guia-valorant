**Integrantes:** Arthur Morais | Kauã Brandon | Yohan Heitor

---

# Valorant - Site em HTML para Projeto de Front-End UNIFACISA

Site simples sobre coisas básicas do **Valorant**, jogo da RIOT GAMES, feito como trabalho de HTML. O projeto tem três páginas ligadas entre si por links (`<a>`), com informações sobre mapas, personagens e skins de armas.

## Páginas

| Página | Arquivo | Conteúdo |
| --- | --- | --- |
| Mapas | `mapas.html` | Lista de mapas na rotação, campo de busca, galeria com descrição de cada mapa e dicas por mapa |
| Personagens meta | `Personagensmeta.html` | Lista dos personagens mais fortes, galeria com descrições, tabela com posição, habilidade e função e depoimentos de jogadores |
| Skins | `skins.html` | Lista das armas que mais valem a pena comprar skins, tipos de arma, destaques, tabela comparativa e campo de busca |

## Tags de HTML utilizadas

- **Estrutura semântica:** `header`, `nav`, `main`, `section`, `article`, `footer`, `figure`, `figcaption`
- **Texto e títulos:** `h1` a `h3`, `p`, `strong`, `div`, `blockquote`, `cite`
- **Links:** `a`
- **Listas:** `ol`, `ul`, `dl`, `dt`, `dd`
- **Imagens:** `img`
- **Formulário:** `form`, `label`, `input`, `button`
- **Tabela:** `table`, `caption`, `thead`, `tbody`, `tr`, `th`, `td`
- **Conteúdo interativo:** `details`, `summary`

## CSS

O CSS fica em arquivos separados, na pasta `css/`: um arquivo `base.css` com o estilo comum a todas as páginas (cores, cabeçalho, menu, tabelas, cards e rodapé) e um arquivo para cada página (`mapas.css`, `personagens.css` e `skins.css`) com os estilos específicos. O visual segue as cores do Valorant (vermelho `#ff4655` e fundo escuro) e o layout se adapta a telas menores com `@media`.

## Estrutura de pastas

```
Valorant/
├── html/
│   ├── mapas.html
│   ├── Personagensmeta.html
│   └── skins.html
├── css/
│   ├── base.css
│   ├── mapas.css
│   ├── personagens.css
│   └── skins.css
├── img/
│   └── (imagens usadas nas páginas)
└── README.md
```

## Como executar

1. Baixe ou clone o repositório:
   ```bash
   git clone https://github.com/arthur-moraiss/Guia-valorant.git
   ```
2. Abra a pasta do projeto e entre em `Valorant/html/`.
3. Dê dois cliques em qualquer arquivo `.html` para abrir no navegador, ou use a extensão **Live Server** no VS Code.
4. Use o menu de navegação no topo para trocar de página.

## Observações

- Os campos de busca são apenas ilustrativos e não têm função, conforme orientação do professor solicitada pelo Canvas nas etapas do projeto.
- Os preços e as informações do jogo funcionam conforme a última atualização.
