## Versão do Processing

Processing v3.0 beta

Native Processing IDE

## Wiki

Este wiki é estruturado de forma a explicar o projeto para uma pessoa que nunca teve contato com o MCQB.
Aqui registramos as diretrizes, idéias, problemas, soluções e quaisquer assuntos que sejam relevantes ao contexto do projeto.

### Estrutura do Wiki

Como o wiki do gitHub não oferece muitas opções de estrutura, tomamos algumas decisões para nos ajudar a estruturar as páginas:

* Sempre que possível, agrupar páginas sobre o mesmo assunto. Isso ajuda a diminuir a estrutura do wiki;
* Caso uma página sobre um assunto seja difícil de gerenciar, então quebramos essa página em diversas páginas separadas com o prefixo do assunto. Exemplo: [Ideias] Nome da ideia;
* Páginas do wiki não devem ter acentos no nome. Isso dá problemas na hora de fazer links e na hora de exibir no índice de páginas. É que o wiki diferencia letras acentuadas das não acentuadas, então se mudar o nome de uma página precisa mudar os links pra ela.

## Estrutura dos arquivos de código

Dividimos o repositório da seguinte forma:

**master** — dedicado ao Ecosystem Project

**mcqb-ennio** – exercícios e variações do Ennio

**mcqb-fabio** – exercícios e variações do Fabio

E claro que sempre que houver a necessidade, criamos um branch do master para testes e depois fazemos um merge.

Para os branches pessoais, vamos seguir a estrutura de capítulos do livro. E para o projeto Ecosystem, vamos seguir pelo número dos exercícios. Veja nomenclatura abaixo.

### Nomenclatura
````
[livro-mcqb]

-> chp01

----> exercise01

--------> exercise01.pde

----> example01

--------> example01.pde

----> exercise02

--------> exercise02.pde

----> exercise02-va01 (-vaXX para variações)

--------> exercise02-va01.pde

----> exercise03

--------> exercise03.pde

-> chp02

----> ...

[ecosystem]

-> mcqb-chp01

----> mcqb-chp01.pde

-> mcqb-chp02

----> mcqb-chp02.pde

[README.md]
````

## Issues

As issues servem tanto para resolver problemas do código como para documentar coisas no wiki.

* Labels: identificam o tipo de problema. Exemplo: bug/melhoria/questão
* Milestones: identificam a que parte do projeto se refere. Exemplo: setup inicial; livro; mcqb; projeto-paralelo01; etc
* Colocamos o capítulo do livro no título da issue

## Assets (Adobe CC)

- Os arquivos .PSD, .AI e outros arquivos grandes serão armazenados fora do GitHub, em um [diretório compartilhado](https://assets.adobe.com/files?location=https%3A%2F%2Fcc-us1-prod.adobesc.com%2Fapi%2Fv1%2Fmounts%2F627537a7-0237-4d3e-8b9d-37f79ca699d0) do Adobe Creative Cloud.
- Neste mesmo diretório colocaremos as diversas imagens que forem geradas pelos sketches, até escolhermos aquelas que farão parte de um post de blog, por exemplo. 

## Reuniões

Vamos começar nos reunindo semanalmente por Skype (data a se estabelecer).

A cada encontro, revemos o que foi feito da semana que passou e estabelecemos novas tarefas para a semana seguinte.

No caso de um de nós não acompanhar a progressão dos exercícios, então o outro que está adiantado deverá esperar produzindo variações de exercícios já existentes.

As reuniões estão documentadas em [[Meetings]].

## Bugs e Problemas

Sempre que houver algum bug ou problema que afete o trabalho deste projeto, vamos documentar na página de [[bugs e problemas|Bugs-e-Problemas]].

## Atualização do Índice do Livro

Sempre que concluirmos um exercício ou variação de um exercício, vamos adicionar um link da página do site para o [[Índice do livro|Indice do livro]].


## Cabeçalho para os sketches

`/*`

`MCQB is an artistic project by Ennio Franco and Fabio Sasseron`
`Check it out: http://whysasse.github.io/mcqb/about/`

`Nature of Code | Chapter 01 | Exercise 1.4 | Variation 1`
`"Fireflies in the sky"`

`*/`