## Histórico de Revisões

Data|Versão|Descrição|Autor
-----|------|---------|-------
01/04/2016|1.0|Criação do documento|João Guilherme
24/06/2016|2.0|Atualização|Cristiano Costa

# 1. Introdução

### 1.1 Finalidade

Este documento apresenta uma visão geral abrangente da arquitetura do sistema e utiliza uma série de visões arquiteturais diferentes para ilustrar os diversos aspectos do sistema. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao sistema.

### 1.2 Escopo
		
Levando em consideração os casos de uso, o documento vai agrupar as partes significativas referentes a arquitetura, como exemplo, a divisão entre camadas e pacotes.

### 1.3 Definições, Acrônimos, e Abreviações

Checar [Glossário](Glossário).

### 1.4 Referências

[[Casos De Uso]]

[Requisitos e Rastreabilidade](Requisitos-e-Rastreabilidade)
	
### 1.5	Visão Geral

O documento se organiza de acordo com a visão arquitetural que será aplicada ao projeto



##  2. Representação da Arquitetura


No SGP será utilizada uma arquitetura MVC (Model, View, Controller), sendo utilizado o padrão DAO para a persistência no banco de dados.

A arquitetura MVC é interessante pela reusabilidade de código, facilita o desenvolvimento em paralelo, reduz o esforço na manutenção, pois as alterações efetuadas não afetam as outras camadas do sistema.

A seguir é detalhada a função de cada uma das camadas do MVC  

**Controller:** O controller enviará comandos para a model, atualizando seu estado.

**Model:** A model, armazena os dados e notifica quando existe uma mudança em seu estado

**Visão:** Gera uma representação visual das instruções que recebe e informações que constam na model.

**DAO:**  DAO é responsável por gravar e ler os dados diferente da  Model, a qual é  responsável por pedir para alguém que o faça.

![mvcd](http://i.imgur.com/Zc3cya7.jpg)
 
#  3. Metas e Restrições de Arquitetura

* O sistema deve ser desenvolvido com a linguagem Java 
* O sistema deve utilizar o banco de dados MySQL.

# 4. Diagrama De Classes 

## 4.1 Geral

![ClassDiagram](http://i.imgur.com/skMVRNZ.png)

# 5. Visão Lógica

A visualização lógica do aplicativo é composta de quatro pacotes principais, sendo eles: View, Model, Controller e DAO.
No pacote View estarão as classes para os formulários utilizados, como criação e alteração de usuário e eventos, as classes de exibição de listagens, geração de PDF, as classes para menus e busca de funcionários.
No pacote Controller estarão as classes responsáveis por integrar as telas da interface ao sistema do aplicativo, gerenciando os registros de usuários e eventos.
No pacote Model estarão as classes que representaram as entidades da aplicação, ou seja, classes representando um usuário e os eventos.
No pacote DAO estarão as classes responsáveis pela comunicação entre a aplicação e o Banco de Dados.
Para realização das interações entre o que o usuário, este faz alguma solicitação ao aplicativo, essas solicitações são recebidas pela View, passadas para a Controller, que é a intermediadora, e leva para a Model para tentar gerar o objeto. Obtendo sucesso, a Controller entra em contato com a DAO para esta entrar em contato com o Banco de Dados para efetivar as alterações da Model na base de dados.

## 5.1 Visão Geral
![comunicacao-pacotes](http://i.imgur.com/efnYNnR.png)

A **View** contém os componentes gráficos do sistema e se comunicam com as classes da camada _Controller_.

A **Controller** contém as classes que  pode se comunicar com todas as classes das outras camadas, formando uma comunicação com a View, DAO e Model.

A **Model**tem as classes correspondentes ao domínio , e obtém as regras de negócio . Se comunica com a  camada **Controller** 

A **DAO** contém as classes de comunicação com o banco de dados.

# 6. Visão de Implementação
## 6.1 Model
Na visão geral do pacote model encontra-se as classes de domínio do sistema. Para sua composição foram utilizados os padrões **Decorator** para adição dinâmica dos tipos de eventos e o padrão **Strategy** para seleção em tempo de execução do tipo de geração da folha de ponto.
Pode-se visualizar este modelo em [Diagrama de Classes](https://github.com/joaaogui/Desenho/wiki/Documento-de-arquitetura#4-diagrama-de-classes) 

## 6.2 Controller
Para o pacote controller estão descritas as classes responsáveis pelas ações aos solicitadas pela View e que realiza a conexão entre ou outros pacotes de classes, DAO e Model.
![controller](http://i.imgur.com/FADfKoK.jpg)

## 6.3 View
O pacote view encontram-se as classes responsáveis pela apresentação da aplicação ao usuário, realiza as operações descritas pelas classes controllers.
![view](http://i.imgur.com/D0GUccY.jpg)

## 6.4 DAO
A seguir a diagramação das classes referentes à camada DAO, responsável para a persistência no banco. Neste pacote foi implementado o padrão de projeto **Singleton** ao qual permite apenas uma instância a cada conexão.
![dao](http://i.imgur.com/o771vg8.jpg)

# 7. Visão De Dados

Na visão de dados é apresentado o modelo lógico relacional utilizado no SGP.
Para a persistência no banco de dados foi utilizado o framework Hibernate, este framework em sua lógica utiliza dos padrões **Proxy**, **Domain Model** e **Factory**.
![db](http://i.imgur.com/bbAOQfE.png)

# 8. Visão De Implantação

O SGP será utilizado nos computadores administrativos do centro educacional, os quais utilizam o sistema operacional _Windows 7 Ultimate_. 

OBS: Para a execução do SGP, é necessária a instalação do _Java Virtual Machine (JVM)_ e do banco de dados MySQL nas máquinas.

Para a execução da aplicação serão seguidos os seguintes passos, como mostrado na imagem a seguir:

* Existirá um atalho na área de trabalho de cada computador, chamado SGP, com o logo da aplicação.
* Esse atalho redireciona para um arquivo _.bat_, o qual contem o código que inicia a aplicação.
* Depois de executado o _.bat_ o  _Java Virtual Machine (JVM)_, mais especificamente na versão 1.8, entra em ação, executando o SGP.jar, sendo esse a aplicação em si.
* Depois da .jar rodando, ele acessa a base de dados do SGP, sendo ela o MySQL.

![](http://i.imgur.com/wMC31UB.png)
