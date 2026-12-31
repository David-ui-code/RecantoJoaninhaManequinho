# Recanto Joaninha & Manequinho

Site do Recanto Joaninha & Manequinho, um residencial para idosos. O visual segue o desenho da logo, com as joaninhas Manequinho (boina marrom) e Joaninha (coroa com flor rosa).

## Situação atual

Fase de escolha do visual. Há três protótipos navegáveis, cada um com página inicial e página Sobre nós. Depois da aprovação de um deles, a versão final vai para o `index.html`, que por enquanto mostra os três protótipos para comparação.

| Protótipo | Ideia |
| --- | --- |
| 1. Jardim de Casa | Fotos grandes que encontram um jardim desenhado |
| 2. Livro Ilustrado | A casa toda desenhada no traço da logo |
| 3. Abraço | Círculos do selo da logo e respostas às dúvidas da família |

### Falta para a versão final

- Escolha do protótipo.
- Número do WhatsApp (o botão Agendar visita ainda abre a conversa sem destinatário).
- Nome, foto e apresentação dos dois criadores.
- Endereço, horário de visitas, serviços de saúde e número do alvará sanitário.
- Fotos reais da casa. As atuais são ilustrativas, do Unsplash.

## Estrutura

| Caminho | Para que serve |
| --- | --- |
| `index.html` | Página inicial do site (por enquanto, com os três protótipos) |
| `prototipos/prototipos-recanto.html` | Os três protótipos em um arquivo só, para teste |
| `images/` | Imagens do site (ainda vazia) |
| `videos/` | Vídeos do site (ainda vazia) |

O Git não registra pastas vazias, então `images/` e `videos/` só aparecem no GitHub quando tiverem arquivos.

## Como testar os protótipos

Baixe o arquivo `prototipos/prototipos-recanto.html` e abra no navegador, no computador ou no celular. Não é preciso instalar nada. As fontes vêm da internet; sem conexão, a página usa uma fonte comum.

## Histórico

Atualizado a cada `git push`, com o mais recente primeiro.

### 31/12/2026

- `index.html` passa a mostrar os três protótipos, com o mesmo conteúdo de `prototipos/prototipos-recanto.html`.
- Adicionados os três protótipos do site para teste, com páginas Sobre nós, versão para celular, animações ao rolar, parallax e botão de voltar ao início.
- Criado este README, com a descrição do projeto e o histórico de mudanças.
- `index.html` movido da pasta `videos/` para a raiz do projeto.
- Primeiro commit, com a estrutura inicial do projeto.
