# Memórias Técnicas

**Memória Técnica 1 - Demanda para instancia unica para persistência no banco**

**Fator de Significância Arquitetural:** Analisando a persistência de informações no banco de dados, foi observado a necessidade de uma instancia unica que controlasse esse fator, sem que houvesse a chance de que a concorrência ou a ocorrência de várias persistências no banco na mesma execução do projeto, pudessem afetar o desempenho ou até a confiabilidade do sistema.

**Solução:** para resolver o problema supracitado, o padrão _Singleton_ surge como forte alternativa, já que com ele existe um ponto de acesso único a o objeto onde o mesmo é implementado, no nosso caso, a Classe DAO, responsável pela persistência

**Pendências:** Não se aplica.

**Alternativas:** nenhuma alternativa relevante foi considerada.