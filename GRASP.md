## Padrões GRASP

|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|04/05/2016|1.0| Definição dos Padrões GRASP |Cristiano Costa|
|05/05/2016|1.1| Adicionando Digrama de Sequencia - Criador |Cristiano Costa|
|05/05/2016|1.2| Corrigindo diagrama polimorfismo |Cristiano Costa|

### Diagrama de Classes

![ClassDiagram](http://i.imgur.com/4bys77G.jpg)

### Baixo Acoplamento (Low Coupling)

Devido à quantidade de itens necessários para o cadastro do funcionário, se fez necessário a divisão em subclasses e suas devidas responsabilidades, afim de se obter um **baixo acoplamento** entre as classes.

![lowCoupling](http://i.imgur.com/26nQund.jpg)

### Criador (Creator)

Responsabilidade delegada à classe FolhaDePonto para a criação de instâncias referentes à listagem de empregados e geração de PDF a partir da qual. Para isso se fez uso do padrão **criador**.

![creator](http://i.imgur.com/Zb2i5UP.jpg)

![creator_ds](http://i.imgur.com/C0W6sym.jpg)

### Especialista (Expert)

A classe que descreve o evento é responsável para o cálculo de dias de abono para determinado funcionário, para isso se fez uso do padrão **especialista** para essa delegação.

![expert](http://i.imgur.com/RH9vrN2.jpg)

### Polimorfismo (Polymorphism)

Devido ao fato de ter diferentes eventos com comportamentos semelhantes, foi interessante uma modelagem ao qual é possível aplica o conceito, padrão de **polimorfismo**.

![polymorphism](http://i.imgur.com/SuRj45j.jpg)