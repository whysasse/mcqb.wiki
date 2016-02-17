**Nós escolhemos o gitHub como servidor**

Temos algumas opções de servidor git. Aqui estão algumas características de cada um para decidirmos qual usar. 

## GitHub
- os repositórios gratuitos são públicos (todos podem ver), mas podemos impedir modificação pra quem não for colaborador do repo. 
- não tem limite de uso de disco mas avisa quando chega em 1gb (https://help.github.com/articles/what-is-my-disk-quota/)
- arquivos não podem ter mais que 100mb. Sugestão: usar Dropbox ou Box.
- tem um sistema integrado de issue tracker (pra colocar bugs, TODOs, etc)
- tem wiki integrado (para documentação, referências, etc.)
- tem webserver integrado: dá pra gerar um site público pro projeto, com blog e tudo mais. 

## Bitbucket
- os repositórios gratuitos podem ser privados. 
- uma conta gratuita pode ter até 5 colaboradores num repo privado.
- tem 2gb de limite de uso de disco (https://confluence.atlassian.com/pages/viewpage.action?pageId=273877699)
- arquivos não podem ter mais que 2gb. Sugestão: usar Dropbox ou Box.
- tem um sistema integrado de issue tracker (pra colocar bugs, TODOs, etc)
- tem wiki integrado (para documentação, referências, etc.)

## Dreamhost
- tem espaço ilimitado
- não tem informação sobre limite de tamanho de arquivo
- a [documentação](http://wiki.dreamhost.com/Git) no wiki do dreamhost parece desatualizada. Será que é porque as pessoas preferem usar GitHub ou Bitbucket?
- o servidor no dreamhost já tem git instalado, mas é uma versão (BEM) anterior àquela que o fá tem no mac. primeiro que o fá acha isso estranho, e depois que isso obriga a gente a instalar uma versão anterior no mac pra poder funcionar com o dreamhost. 
- tem de instalar um componente de segurança pra impedir que qualquer um possa clonar e dar commit nos nossos repositórios. mais uma coisa pra tomar conta. 
- Depois que o Fá passou aquele perrengue dos sites hackeados, ele ficou mineiramente desconfiado de colocar coisas no dreamhost. A gente está pela nossa própria sorte, em comparação com o GitHub ou o Bitbucket que tem uma equipe por trás solucionando os buracos de segurança. 
- não tem wiki integrado, não tem webserver, nada. é na raça, quer dizer, na linha de comando. 