# 🎯 Jogo da Forca — Banco de Dados

Jogo da forca para estudar os conceitos de **Banco de Dados** de um jeito divertido: tipos de dados, constraints, chaves e termos de SQL.

🔗 **[Jogar agora](https://abreu-23.github.io/forca-banco-de-dados/)**

![Tela do jogo](screenshot.png)

## Sobre o projeto

Criei este jogo para revisar o conteúdo da disciplina de **Banco de Dados** do curso de Análise e Desenvolvimento de Sistemas na UNICID. Cada palavra vem com até três dicas, que vão do conceito ao exemplo prático. Assim, o jogo também funciona como material de revisão.

## Funcionalidades

- 24 termos de Banco de Dados, cada um com 3 dicas progressivas
- 6 chances, com o boneco sendo desenhado em SVG a cada erro
- Funciona com o **teclado do computador** ou clicando nas letras
- Aceita palavras com acento (ex.: a letra `A` revela o `Á` de "PRIMÁRIA")
- Botões para pedir mais uma dica, revelar a palavra ou sortear outra
- Layout responsivo, funciona no celular

## Temas abordados

| Categoria | Termos |
|---|---|
| Tipos de dados | VARCHAR, INTEGER, BOOLEAN, FLOAT, DATETIME |
| Constraints | NOT NULL, UNIQUE, DEFAULT, CHECK, AUTO INCREMENT |
| Chaves | CHAVE PRIMÁRIA, CHAVE ESTRANGEIRA |
| Estrutura | BANCO DE DADOS, SCHEMA, TABELA, COLUNA, LINHA, CAMPO, INDEX |
| Operações e recursos | CONSULTA, QUERY, JOIN, TRIGGER, BACKUP |

## Tecnologias

- HTML5
- CSS3 (Flexbox e Grid)
- JavaScript puro, sem bibliotecas nem frameworks

## Como rodar localmente

Não precisa instalar nada:

```bash
git clone https://github.com/abreu-23/forca-banco-de-dados.git
cd forca-banco-de-dados
```

Depois é só abrir o arquivo `index.html` no navegador.

## Como adicionar novas palavras

As palavras ficam no array `BANK`, dentro da tag `<script>` do `index.html`. Para incluir um termo novo, adicione um objeto com a palavra e três dicas:

```js
{ word: "VIEW", hints: [
  "Tabela virtual criada a partir de uma consulta",
  "Não armazena dados próprios",
  "Útil para simplificar consultas complexas"
]}
```

## Autor

**Luccas Abreu Almeida de Jesus**
Estudante de Análise e Desenvolvimento de Sistemas — UNICID

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/luccas-abreu-029b20191/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/abreu-23)

## Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
