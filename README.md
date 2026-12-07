# Panificadora Brasil — Landing Page

Página institucional de demonstração para a Panificadora Brasil, padaria e confeitaria em Teresina–PI.

O projeto é feito apenas com **HTML, CSS e JavaScript**, sem instalação ou build. Basta abrir o `index.html` no navegador.

## Estrutura

```text
PanificadoraBrasil/
├─ index.html
├─ assets/
│  ├─ css/styles.css
│  ├─ js/main.js
│  ├─ img/
│  └─ favicon.svg
├─ Dados/
│  └─ relatorio_panificadora_brasil_teresina.pdf
└─ README.md
```

## Como abrir

1. Abra a pasta do projeto.
2. Dê dois cliques em `index.html`.

Para testar com um servidor local (opcional):

```bash
python -m http.server 8000
```

Depois acesse `http://localhost:8000`.

> O mapa do Google e as fontes do Google precisam de conexão com a internet. As fotos ficam salvas na própria pasta `assets/img`.

## O que a página tem

- Cabeçalho fixo com menu mobile.
- Hero com foto, chamada principal e botões de ação.
- Diferenciais da padaria.
- Cards de produtos: pães, bolos, esfirras, pastéis, salgados e encomendas.
- Seção sobre a padaria com nota e horário.
- Bloco de encomendas para eventos.
- Galeria com lightbox.
- Localização com mapa incorporado.
- Links de WhatsApp com mensagem pronta.
- Layout responsivo, foco visível e respeito a `prefers-reduced-motion`.

## Dados usados

As informações vieram do relatório em `Dados/relatorio_panificadora_brasil_teresina.pdf`:

- Nome: Panificadora Brasil.
- Endereço: Rua Gabriel Ferreira, 1511 — Mafuá/Centro Sul, Teresina–PI, CEP 64000-250.
- Telefone: (86) 99815-1180.
- Horário: segunda a sábado, 06h às 20h; domingo fechado.
- Produtos: pães, bolos, esfirras (incluindo carne de sol), pastéis, salgados, enroladinhos de frango e encomendas para eventos.
- Reputação: aproximadamente 4,5/5 com cerca de 487 avaliações públicas.

### Pontos que precisam de confirmação

O próprio relatório alerta que alguns dados não foram confirmados diretamente com o estabelecimento. Antes de publicar a página como site oficial, confirme:

- Se o telefone/WhatsApp **(86) 99815-1180** pertence a esta unidade.
- Se o endereço e o horário continuam corretos.
- Se a nota e a quantidade de avaliações ainda são as mesmas.
- Quais produtos e serviços estão disponíveis atualmente.
- Se a padaria possui Instagram, Facebook ou outro canal oficial.

Não foram inventados preços, história da empresa, depoimentos com nomes, redes sociais ou vínculo com o CNPJ citado no relatório. O texto do rodapé deixa claro que se trata de um projeto demonstrativo.

## Fotos

As imagens são ilustrativas, não são fotos oficiais do estabelecimento. Todas foram baixadas do **Pexels**, que permite uso gratuito:

- Hero: foto 28826563.
- Pães: foto 7543099.
- Bolos: foto 37711037.
- Esfirras: foto 33339576.
- Pastéis: foto 6054485.
- Salgados: foto 17409458.
- Encomendas: foto 33846217.
- Sobre: foto 31459831.
- Galeria: fotos 40972295, 12660003, 39704889, 38598140, 34637889 e 13559259.

Licença: <https://www.pexels.com/license/>

Se a padaria enviar fotos reais, basta substituir os arquivos em `assets/img` mantendo os mesmos nomes ou atualizar os caminhos no `index.html`.

## Como personalizar

- **WhatsApp:** procure por `5586998151180` em `index.html` e `assets/js/main.js`.
- **Endereço, horário e textos:** edite o `index.html`.
- **Cores e fontes:** altere as variáveis no início de `assets/css/styles.css`.
- **Fotos:** substitua os arquivos em `assets/img` e, se necessário, os `src`/`srcset`.
- **Mapa:** troque o endereço dentro do `iframe` na seção `#localizacao`.

## Observação

Esta página foi criada como demonstração comercial. Antes de publicar, revise os dados com o responsável pela Panificadora Brasil.
