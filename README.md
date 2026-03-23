# Desenvolvimento-Web---Grid-layout
Projeto da faculdade 2026 de ADS.


 ATIVIDADE PRÁTICA
NOME DO CURSO: CST em Análise e Desenvolvimento de Sistemas
DOCENTE: Airan Arinê Possamai UNIDADE CURRICULAR: Desenvolvimento Web

AV 01 - Trabalho
CSS Grid Layout
Trabalho desenvolvido em duplas.
Prazo de entrega: consultar no AVA.

O CSS Grid Layout é uma ferramenta que permite a criação de layouts bidimensionais, baseado em
grade, em página web, utilizando HTML e CSS. No modelo de layout de grade, os filhos de um contêiner de
grade podem ser posicionados em slots arbitrários em uma grade de layout predefinida de tamanho fixo ou
flexível.
O algoritmo de layout padrão, o layout de fluxo, foi projetado para documentos digitais. O layout da
tabela é projetado para tabular dados. O flexbox é projetado para distribuir itens ao longo de um eixo. O
CSS Grid é incrivelmente poderoso, podendo usá-lo para construir layouts complexos que se adaptam com
fluidez com base em uma série de restrições.

Neste trabalho você vai contextualizar e demonstrar o uso do CSS Grid Layout.

Os entregáveis deste trabalho são:

1. Fundamentação Teórica (Documento de Texto)
a. O que é o CSS Grid Layout
• Definição e histórico do Grid Layout no CSS.
• Mudança de paradigma do layout unidimensional (Flexbox) para o bidimensional.
b. Por que utilizar Grid Layout
• Benefícios em projetos responsivos.
• Controle preciso sobre linhas, colunas e alinhamentos.
• Redução do uso de frameworks externos.
c. Passo a passo para utilizar Grid Layout
• Definir o container como display: grid.
• Criação de linhas e colunas com grid-template-rows e grid-template-columns.
• Definição de áreas nomeadas com grid-template-areas.
• Posicionamento explícito e implícito de elementos.
• Explique detalhadamente: Grid Container, Grid Item, Grid Line, Grid Track, Grid Cell, Grid
Area.
d. Dimensionamento avançado
• Diferencie o uso de fr, minmax(), clamp(), e as estratégias de auto-fill vs auto-fit.
e. O que é uma grid no contexto do CSS
• Conceitos de track, cell, area, line, gap.
• Diferença entre grid implícita e explícita.
• Anatomia visual de uma grid.
f. Como as grids podem ser utilizadas (linhas e colunas)
• Layouts simétricos e assimétricos.
• Fr units (fr) vs unidades fixas (px, em, %).
• Utilização de funções como minmax(), repeat() e auto-fit/auto-fill.
g. Como fazer o aninhamento de grids
• Grid dentro de grid (nested grids).
• Estratégias de encapsulamento de layout (componentização).
• Reutilização e escalabilidade de grids complexas.
• Responsividade em grids aninhadas.
h. Grid Responsivo
• Uso de media queries para adaptar o grid a diferentes tamanhos de tela.
• Técnicas de mobile-first com grid.
• Exemplo de uso de grid-auto-flow e subgrid.
2. Exemplo prático de uso (.ZIP com HTML, CSS e imagens).
Desenvolva um site institucional responsivo para uma empresa fictícia ou real, aplicando conceitos
avançados de Grid.
Requisitos obrigatórios
• Estrutura semântica: uso rigoroso de <header>, <nav>, <main>, <section>, <article>,
<aside> e <footer>.
• O layout principal deve ser gerenciado via grid-template-areas.
• O site deve se adaptar sem "quebras", utilizando no mínimo 3 breakpoints (Mobile, Tablet
e Desktop).
Página inicial
1. Header e nav: menu que se transforma de uma lista vertical (mobile) para uma grade
horizontal complexa (desktop).
2. Seção "Quem Somos": breve histórico da empresa. Texto com a missão, visão e
valores. Imagem da equipe ou da sede da empresa. Use grid para alinhar imagem e texto
lado a lado.
3. Seção "Serviços": cards de serviços. Ícone ou imagem representativa. Nome do
serviço. Breve descrição.
o Desafio: Pelo menos um card deve ocupar 2 colunas ou 2 linhas (gridcolumn/row: span 2) para destacar um serviço premium.
4. Seção "Diferenciais": Uso de grid-auto-flow: dense para organizar ícones de tamanhos
variados sem deixar espaços vazios.
5. Rodapé: Endereço, e-mail e telefone. Links para redes sociais.
Página interna com informações de um produto da empresa.
Seção 1: Apresentação do Produto/Serviço
• Nome do produto/serviço como título.
• Imagem destacada.
• Parágrafo de introdução explicando o que é.
Seção 2: Características principais
• Lista ou tabela com especificações técnicas ou recursos.
Seção 3: Benefícios para o cliente
• Apresentar os problemas que o produto resolve.
• Pode usar ícones ou cards em grid (3 ou 4 por linha no desktop).
Seção 4: Depoimentos ou avaliações
• Exibição de comentários de clientes satisfeitos.
• Nome, foto e nota (se quiser dar um ar mais comercial).
• Use uma grid para layout de cards de depoimento.
Seção 5: Call to Action (Chamada para ação)
Um botão do tipo (estilizado com destaque e posicionado no centro da grid):
o "Solicite uma demonstração" o "Entre em contato" o "Compre agora". 
