|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|28/03/2016|1.0| Cronograma dos contratos cadastrarFuncionário() e registrarEvento()|Cristiano Costa|

#Contratos de Operação

## Contrato de Operação: cadastrarFuncionário

|Nome|cadastrarFuncionario()|
|----|------|
|**Responsabilidades**|Dispor das informações necessárias para ser realizado o cadastro dos funcionários do CE.|
|**Tipo**|Sistema|
|**Referências**|UC01|
|**Anotações**|Realizado pelo Técnico Administrativo|
|**Exceções**|Mensagem de erro caso falte informações em algum campo obrigatório ou não validado em algum campo|
|**Saída**|Cadastro do funcionário realizado com sucesso|
|**Pré-condições**|Técnico administrativo solicitar cadastro no sistema|
|**Pós-condições**|Criação de um novo funcionário; Liberação para cadastro de um novo evento.|

## Contrato de Operação: registrarEvento

|Nome|registrarEvento()|
|----|------|
|**Responsabilidades**|Registrar um evento específica para um determinado funcionário.|
|**Tipo**|Sistema|
|**Referências**|UC02|
|**Anotações**|Realizado pelo Técnico Administrativo|
|**Exceções**|Mensagem de erro caso não seja possível o cadastro em dia específico; Caso seja abono respeitar [\[RN03\]](Regras-de-negócio); Respeitar [\[RN04\]](Regras-de-negócio), [\[RN05\]](Regras-de-negócio)|
|**Saída**|Evento registrado e atribuído à determinado funcionário|
|**Pré-condições**|Funcionário ter cadastro no sistema; Regras de negócio respeitadas|
|**Pós-condições**| *Evento registrado;
                    *Evento atribuído ao funcionário;
                    *Evento impresso na Folha de Ponto;|