# Projeto WebAPI Colaborativo Disciplinas

Nosso Grupo foi responsabilizado de fazer uma Webapi para disciplinas usando atributos: id, nome, curso, carga horaria e professor que leciona. A linguagem sendo usada é C# com implementação na Controller as funções: GET, POST, PUT, DELETE. Além disso foi requisitado uso de swagger para descrever APIs RESTful expressas usando JSON com um teste de framework XUnit e Moq para cada função criada na Model.

Professor Pedro solicitou a implementação de 3 issues no projeto, conforme abaixo:
 
1. Adicionar a Classe Professor 
2. Criar a Controller do Professor para localizar a Gradução por Id. 
3. Teste Unitário

***

Swagger

![](https://github.com/danielmoraiscgr/WebAPiColaborativo/blob/danielDev/Imagens/WebApiColaborativoImagem1.png)

Listagem de Disciplinas (GET "/api/Disciplina")

![](https://github.com/danielmoraiscgr/WebAPiColaborativo/blob/danielDev/Imagens/WebAPIColaborativoImagem2.png)

Passo para buscar a graduação do professor

Primeiro, conforme a imagem abaixo, clique em GET / api/Professor/graduacao/{id}. 

![](https://github.com/danielmoraiscgr/WebAPiColaborativo/blob/danielDev/Imagens/WebApiColaborativoImagem3.png)

Logo que aparecer a imagem abaixo, clique em Try it out. 

![](https://github.com/danielmoraiscgr/WebAPiColaborativo/blob/danielDev/Imagens/WebAPIColaborativoImagem4.png)

E depois digite o Id do professor para buscar a graduação do mesmo. 

![](https://github.com/danielmoraiscgr/WebAPiColaborativo/blob/danielDev/Imagens/WebApiColaborativoImagem5.png)

Assim que informar o Id e clicar em Executar o resultado será exibido conforme imagem abaixo. 

![](https://github.com/danielmoraiscgr/WebAPiColaborativo/blob/danielDev/Imagens/WebAPIColaborativoImagem6.png)


> Atividade

https://github.com/pdroneto/devColaborativoProd 

> Referencias
* [Linguagem C#](https://docs.microsoft.com/pt-br/dotnet/csharp/tour-of-csharp/)
* [Swagger](https://www.ibm.com/docs/pt-br/integration-bus/10.0?topic=ssmkhh-10-0-0-com-ibm-etools-mft-doc-bi12018--htm)
* [Framework Xunit](http://www.macoratti.net/19/09/cshp_xunitb1.htm)
* [Framework Moq](https://www.devmedia.com.br/mocking-em-testes-unitarios-com-o-framework-moq/36724)
* [Controller :GET, POST, PUT, DELETE](http://theclub.com.br/Restrito/Revistas/201812/ASPN1812.ASPX)

> Colaboradores do projeto 

1. [Daniel Morais](https://github.com/danielmoraiscgr)
2. [Fabiano Santos](https://github.com/Travelmond)
3. [Lucas Targino](https://github.com/targino99)
