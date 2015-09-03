## Ideia geral
Criamos um [site](http://whysasse.github.io/mcqb/) para divulgar alguns produtos do nosso projeto. 

Decidimos usar o [GitHub Pages](https://pages.github.com) para servir este site, pela praticidade de atualização e por questões de segurança. O GitHub Pages usa o Jekyll para processar arquivos estáticos .md e criar os arquivos .html. 

Vamos usar o template [Hyde](http://hyde.getpoole.com) como ponto de partida. Por enquanto vamos usar o template cru, mas temos planos de melhorar depois. Queremos, por exemplo, incluir thumbnails em cada post. 

### Como configurar o Jekyll localmente
Para poder verificar o site antes de commitar as mudanças, é preciso instalar o Jekyll e ter ele rodando. Para instalar, faça o seguinte: 

1. Verifique a versão do Ruby
    - Abra um terminal e use o comando `ruby --version`. Deve ser maior que 2.0.0.
1. Instale o Bundler.
    - Rode no terminal o comando `sudo gem install bundler`
1. Mude para o diretório `mcqb` e para o branch `gh-pages` (dá pra fazer isto pela app do GitHub). Você deve ver os arquivos do site. 
1. Crie um arquivo chamado `Gemfile` na raiz. Dentro dele, coloque as seguintes linhas e só:
    - `source 'https://rubygems.org'`
    - `gem 'github-pages'`
1. Salve e feche o arquivo. 
1. Verifique a versão do git: `git --version`
    - Se der erro, vai pedir pra atualizar as Command Line Tools ou algo do tipo do Xcode. Fecha o terminal, abre de novo e rode `git --version` de novo. Se rodar sem erro, dá pra continuar a instalação do Jekyll.
1. Rode este comando no terminal: `bundle install`
    - Pode ser que no meio do caminho ela peça sua senha. Entre com a senha e continue. 
1. Senta e espera. Quando terminar de instalar tudo, você já pode usar o Jekyll! 

### Para rodar o Jekyll localmente
- Rode o seguinte comando no terminal dentro do diretório local do site: `bundle exec jekyll serve`
- Abra o endereço indicado num browser e voilà! 

Para terminar o servidor Jekyll, use `ctrl+c`. **Cuidado: não é command, é control!**

### Para atualizar o Jekyll
Rode o seguinte comando no terminal dentro do diretório local do site: `bundle update`

### IMPORTANTE!!!
Para evitar problemas com o GitHub Pages, as seguintes linhas devem ser comentadas no arquivo `_config.yml`:
- `url`
- `baseurl`

### Referências para uso do Jekyll
- [Using Jekyll with Pages](https://help.github.com/articles/using-jekyll-with-pages/)
- [Build A Blog With Jekyll And GitHub Pages](http://www.smashingmagazine.com/2014/08/build-blog-jekyll-github-pages/)
- [Poole, um template para Jekyll](http://getpoole.com): uma boa forma de começar!
- [Hyde, a Jekyll theme](http://hyde.getpoole.com), usa o Poole

## Como incluir sketches numa pagina

Estamos usando o **[processing.js](http://processingjs.org/articles/p5QuickStart.html)**. Os [exemplos do site do Processing](https://processing.org/examples/) usam este método. 

A chamada para este script já foi incluída no head da página. Só é preciso incluir a tag `<canvas>` no corpo da página com a referência para o .pde de seu sketch. Veja o código abaixo.

### Exemplo de código mínimo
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