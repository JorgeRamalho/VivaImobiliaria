# Viva Imobiliária

Site institucional da campanha Chave na Mão, para quem quer reservar, comprar ou alugar um imóvel com a Viva Imobiliária.

🌐 **Site:** [https://vivaimobiliaria.vercel.app/](https://vivaimobiliaria.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/VivaImobiliaria](https://github.com/JorgeRamalho/VivaImobiliaria)

## Sobre

A Viva Imobiliária apresenta, em uma única página, a campanha Chave na Mão: reservar o imóvel com 15% de entrada, parcelados em até 3 vezes. O visitante consulta os imóveis, filtra a vitrine e encontra telefone, WhatsApp e formulário de contato na mesma página. O projeto é um front-end estático: o conteúdo e a interação acontecem no navegador.

## Funcionalidades

- Campanha Chave na Mão, com entrada de 15% da reserva e parcelas em até 3 vezes
- Carrossel de fotos na abertura, com botões, indicadores e respeito à preferência de reduzir animações
- Vitrine de imóveis à venda, para aluguel e lançamentos, com preço, entrada e valor das parcelas
- Busca por tipo, cidade e preço máximo, com aviso quando nenhum imóvel corresponde
- Filtros da grade: todos, venda, aluguel, lançamento e Chave na Mão
- Menu para celular e cabeçalho que muda de estado ao rolar a página
- Formulário de contato com validação de nome e e-mail e confirmação na própria página
- Barra fixa no celular com atalhos para busca, ligação e WhatsApp

## Tecnologias

- HTML, CSS e JavaScript
- JavaScript em módulos (`js/main.js` e `js/modules/`)
- CSS em camadas (`tokens.css`, `base.css` e `components.css`)
- live-server para servir o site no ambiente local
- Google Fonts (Manrope e Playfair Display)

## Como executar

O site é estático. Os módulos JavaScript precisam de um servidor local; o `package.json` sobe o live-server na porta 3000.

```bash
git clone https://github.com/JorgeRamalho/VivaImobiliaria.git
cd VivaImobiliaria
npm install
npm run dev
```

O site abre em `http://localhost:3000`. O comando `npm start` faz o mesmo que `npm run dev`.

## Estrutura do projeto

A documentação complementar está em [`docs/`](docs/README.md).

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página principal do site |
| `css/` | Estilos: tokens, base e componentes |
| `js/` | Navegação, filtros, formulários e carrossel |
| `images/` | Fotos da abertura, dos imóveis e da equipe |
| `html/` | Redirecionamento de endereços antigos para a raiz |
| `docs/` | Pesquisa, mapa, auditoria, identidade e melhorias |
| `package.json` | Scripts para abrir o site localmente |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
