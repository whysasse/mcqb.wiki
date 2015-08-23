# Wiki

Este wiki é estruturado de forma a explicar o projeto para uma pessoa que nunca teve contato com o MCQB.
Aqui registramos as diretrizes, idéias, problemas, soluções e quaisquer assuntos que sejam relevantes ao contexto do projeto.

## Estrutura do Wiki

Como o wiki do gitHub não oferece muitas opções de estrutura, tomamos algumas decisões para nos ajudar a estruturar as páginas:

* Sempre que possível, agrupar páginas sobre o mesmo assunto. Isso ajuda a diminuir a estrutura do wiki;
* Caso uma página sobre um assunto seja difícil de gerenciar, então quebramos essa página em diversas páginas separadas com o prefixo do assunto. Exemplo: [Ideias] Nome da ideia;
* Páginas do wiki não devem ter acentos no nome. Isso dá problemas na hora de fazer links e na hora de exibir no índice de páginas. É que o wiki diferencia letras acentuadas das não acentuadas, então se mudar o nome de uma página precisa mudar os links pra ela.

# Estrutura dos arquivos de código

Vamos seguir a estrutura de capítulos do livro mas vamos criar uma pasta separada para o projeto Ecosystem. Desta forma acharemos os exercícios com facilidade ao mesmo tempo que mantemos todos os arquivos do projeto Ecosystem em um lugar unificado.

## Nomenclatura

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

# Issues

As issues servem tanto para resolver problemas do código como para documentar coisas no wiki.

* Labels: identificam o tipo de problema. Exemplo: bug/melhoria/questão
* Milestones: identificam a que parte do projeto se refere. Exemplo: setup inicial; livro; mcqb; projeto-paralelo01; etc
* Colocamos o capítulo do livro no título da issue