## Ideia geral
Criamos um [site](http://whysasse.github.io/mcqb/) para divulgar alguns produtos do nosso projeto. 

Decidimos usar o [GitHub Pages](https://pages.github.com) para servir este site, pela praticidade de atualização e por questões de segurança. 

Vamos usar o template [Hyde](http://hyde.getpoole.com) como ponto de partida. Por enquanto vamos usar o template cru, mas temos planos de melhorar depois. Queremos, por exemplo, incluir thumbnails em cada post. 

## Referências para uso do Jekyll
- [Using Jekyll with Pages](https://help.github.com/articles/using-jekyll-with-pages/)
- [Build A Blog With Jekyll And GitHub Pages](http://www.smashingmagazine.com/2014/08/build-blog-jekyll-github-pages/)
- [Poole, um template para Jekyll](http://getpoole.com): uma boa forma de começar!
- [Hyde, a Jekyll theme](http://hyde.getpoole.com), usa o Poole

## Como incluir sketches numa pagina

Use o **[processing.js](http://processingjs.org/articles/p5QuickStart.html)** da seguinte forma:
 
1. Baixe o script do site processingjs.com
2. Coloque este script em seu site
3. Inclua uma chamada para este script no head da página
4. Inclua a tag `<canvas>` no corpo da página com a referência para o .pde de seu sketch.

Os [exemplos do site do Processing](https://processing.org/examples/) usam este método. 

### Código mínimo da página
```html
<!DOCTYPE html>
<html>
  <head>
    <title>Hello Web - Processing.js Test</title>
    <script src="processing-1.0.0.min.js"></script>
  </head>
  <body>
    <h1>Processing.js Test</h1>
    <p>This is my first Processing.js web-based sketch:</p>
    <canvas data-processing-sources="hello-web.pde"></canvas>
  </body>
</html>
```
[Ver este trecho de código no Gist](https://gist.github.com/81dffa5a6f68310aa211.git)

### Importante
No site do [processing.js](http://processingjs.org/articles/p5QuickStart.html) existem algumas recomendações quanto a cuidados no uso deste script com libraries. 