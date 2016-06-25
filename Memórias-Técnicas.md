# Memórias Técnicas

## **Memória Técnica 1 - Demanda para instancia unica para persistência no banco**

**Fator de Significância Arquitetural:** Analisando a persistência de informações no banco de dados, foi observado a necessidade de uma instancia unica que controlasse esse fator, sem que houvesse a chance de que a concorrência ou a ocorrência de várias persistências no banco na mesma execução do projeto, pudessem afetar o desempenho ou até a confiabilidade do sistema.

**Solução:** Para resolver o problema supracitado, o padrão criacional _Singleton_ surge como forte alternativa, já que com ele existe um ponto de acesso único a o objeto onde o mesmo é implementado, no nosso caso, a Classe DAO, responsável pela persistência

**Pendências:** Não se aplicam.

**Alternativas:** nenhuma alternativa relevante foi considerada.

## **Memória Técnica 2 - Demanda de adição de novos tipos de evento**

**Fator de Significância Arquitetural:** Considerando o SGP, existem vários tipos de eventos , como abono. férias e greve, porém, além dos eventos pré definidos na criação do sistema, pode vir a ocorrer a criação de novos tipos de eventos caso exista a mudança de lei, ou mudança de gestão no administrativo em questão, portanto é necessário uma forma de criar novos eventos, sem que seja necessário um retrabalho em relação á código e em relação a adição.

**Solução:** Para resolver o problema supracitado, o padrão comportamental _Decorator_ surge como forte alternativa, já que as classes decoradoras oferecem uma alternativa flexível ao uso de herança para estender uma funcionalidade. Além disso, com ele será possível agregar responsabilidades adicionais a um objeto dinamicamente, exatamente a necessidade supracitada.


**Pendências:** Não se aplicam.

**Alternativas:** nenhuma alternativa relevante foi considerada.