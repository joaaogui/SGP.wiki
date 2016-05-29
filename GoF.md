# Singleton

## Problema

* Necessidade de ponto de acesso global e único.
* Perda de informações com novas instanciações.
* Múltiplas threads alterando o banco de dados

## Solução

* Utilizando o padrão singleton, são criados métodos responsáveis pela instanciação das classes, evitando os problemas anteriores, já que :
* O padrão garante que uma classe tenha somente uma instância e fornece um ponto global de acesso para a mesma

## Modelagem

![modelagem](http://i.imgur.com/a7hiYY3.png)

## Implementação 

![implementaçãoSingleton](http://i.imgur.com/b0GLbmW.png)