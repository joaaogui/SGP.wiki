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

# 4. Comunicação dos Pacotes

![comunicacao-pacotes](http://i.imgur.com/efnYNnR.png)

A **View** contém os componentes gráficos do sistema e se comunicam com as classes da camada _Controller_.

A **Controller** contém as classes que  pode se comunicar com todas as classes das outras camadas, formando uma comunicação com a View, DAO e Model.

A **Model**tem as classes correspondentes ao domínio , e obtém as regras de negócio . Se comunica com a  camada **Controller** 

A **DAO** contém as classes de comunicação com o banco de dados.

# 5. Diagrama De Classes 

## 5.1 Geral

![ClassDiagram](http://i.imgur.com/4bys77G.jpg)