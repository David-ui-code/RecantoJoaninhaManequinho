# Recanto Joaninha & Manequinho

Site do Recanto Joaninha & Manequinho, um residencial para idosos. O visual segue o desenho da logo, com as joaninhas Manequinho (boina marrom) e Joaninha (coroa com flor rosa).

## Situação atual

Versão 1.0. O visual escolhido foi o Livro Ilustrado, com a casa toda desenhada no traço da logo. O `index.html` traz a página inicial e a página Sobre nós, no computador e no celular.

### Falta para colocar no ar

Estes dados ainda aparecem no site entre colchetes ou como exemplo:

- Número do WhatsApp (o botão Agendar visita ainda abre a conversa sem destinatário).
- Nome, foto e apresentação dos dois criadores.
- Endereço, horário de visitas, serviços de saúde e número do alvará sanitário.
- Fotos reais da casa. As atuais são ilustrativas, do Unsplash.

## Estrutura

| Caminho | Para que serve |
| --- | --- |
| `index.html` | O site: página inicial e Sobre nós, com as imagens dentro do arquivo |
| `prototipos/tres-prototipos-recanto.html` | Os três protótipos da fase de escolha, guardados como referência |
| `guia-identidade-visual.pdf` | Guia de identidade visual: logo, joaninhas, cores, letras, desenhos e fotos |
| `guia-identidade-visual.html` | O mesmo guia em versão editável |
| `images/` | Logo, joaninhas, ilustrações e fotos de exemplo, com os créditos |
| `videos/` | Vídeos do site (ainda vazia) |

O Git não registra pastas vazias, então `videos/` só aparece no GitHub quando tiver arquivos.

## Como abrir o site

Baixe o `index.html` e abra no navegador, no computador ou no celular. Não é preciso instalar nada. As fontes vêm da internet; sem conexão, a página usa uma fonte comum.

## Histórico

Atualizado a cada `git push`, com o mais recente primeiro.

### 31/12/2026

- Adicionadas na pasta `images/` a logo, as joaninhas sozinhas e juntas, as ilustrações do site e as fotos de exemplo.
- Criado o guia de identidade visual, em PDF e HTML.
- Versão 1.0: escolhido o protótipo 2, Livro Ilustrado, que passa a ser o site no `index.html`.
- Correções no celular: joaninhas e casa centralizadas e inteiras, cartões de "Um dia no Recanto", placas de cuidados, passos da visita, rodapés e emendas entre as seções.
- Arquivo dos três protótipos renomeado para `prototipos/tres-prototipos-recanto.html`.
- `index.html` passa a mostrar os três protótipos, com o mesmo conteúdo de `prototipos/prototipos-recanto.html`.
- Adicionados os três protótipos do site para teste, com páginas Sobre nós, versão para celular, animações ao rolar, parallax e botão de voltar ao início.
- Criado este README, com a descrição do projeto e o histórico de mudanças.
- `index.html` movido da pasta `videos/` para a raiz do projeto.
- Primeiro commit, com a estrutura inicial do projeto.
