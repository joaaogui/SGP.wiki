Especificação de Caso de Uso

##Histórico da Revisão
|Data|Versão|Descrição|Autor|
|------|----|---------|-----|
|29/03/2016|1.0|Criação do Documento|Cristiano Costa|

##1. Introdução

Um caso de uso define um conjunto de instâncias de casos de uso, no qual cada instância é uma seqüência de ações realizada por um sistema que produz um resultado de valor observável para determinado ator.

##1.1 Identificação dos Atores

O sistema em questão possui apenas um ator, sendo representado pelo **Técnico Administrativo**

##1.1 Identificação dos Casos de Uso

|Id|Nome|
|------|----|
|UC01|Cadastrar Funcionário|
|UC02|Cadastrar Evento|
|UC03|Editar Funcionário|
|UC04|Desativar Funcionário|
|UC05|Excluir Funcionário|
|UC06|Validar|
|UC07|Listar Funcionários|
|UC08|Imprimir Folha de Ponto|

##2. Diagrama de Caso de Uso

![UserCase](http://i.imgur.com/rgrQVVA.jpg)

##3. Especificação dos Casos de Uso

## UC001 - Cadastrar Funcionário

### 1. Descrição

Esse caso de uso permite que o técnico administrativo cadastre um funcionário no sistema.

### 2. Atores

Técnico Administrativo

### 3. Pré-Condições

Não se aplica.

### 4. Fluxo Básico(FB)

 **4.1.** A página inicial do sistema apresenta as seguintes opções:

* Cadastro
* Lançamento
* Listagens
* Folha De Ponto

**4.2** O técnico administrativo escolhe a opção de cadastro

**4.3** O sistema solicita o preenchimento dos campos para o cadastro de funcionário [RN01]

**4.4** O técnico administrativo preenche os campos e solicita a confirmação de cadastro

**4.5** O sistema realiza a validação dos dados preenchidos. [RN01] [FE01] [FE02]

**4.6** O sistema realiza o cadastro do funcionário.

**4.7** O caso de uso é encerrado.

### 5. Fluxo Alternativo

Não se Aplica.

### 6. Fluxo De Exceção

**FE01** - Campos para cadastro de funcionário foram preenchidos incorretamente

Este fluxo pode ser chamado nos passos:
Passo 5 do Fluxo Básico

1. O sistema encontra algum erro na validação dos dados.
2. O sistema apresenta uma mensagem de erro. [ME01]
3. O caso de uso retorna ao fluxo de origem.

**FE02** - Campo obrigatório não preenchido

Este fluxo pode ser chamado nos passos:
Passo 5 do Fluxo Básico

1. O sistema encontra algum campo obrigatório que não foi preenchido
2. O sistema apresenta uma mensagem de erro. [ME02]
3. O caso de uso retorna ao fluxo de origem.


### 7. Pós-Condições

Um funcionário deve estar cadastrado no banco de dados.

### 8. Mensagens

**8.1** ME01 - “Campos preenchidos incorretamente”

**8.2** ME02 - “Todos os campos obrigatórios devem ser preenchidos”

### 9. Regras de Negócio

**RN01** - Campos para cadastro de Funcionário

##### Campos de cadastro de profissional (Dados Funcionais)
Campo| Formato| Obrigatório | Padrão
-----------|----------------|-----------------|---------------------- 
Matricula|Número|Sim| 0000.000-0
Nome|Texto|Sim| - 
Tipo|Texto|Sim| Efetivo/Temporário/Terceirizado
Admissão|Data|Sim| 00/00/0000
Endereço| Texto | Sim | -
Bairro| Texto | Sim | -
Cidade| Texto | Sim | -
UF | Texto | Sim | AA
CEP | Número | Sim |  00.000-000
Telefone Fixo | Número | Sim | (00)00000000
Telefone Celular | Número | Não | (00)00000000
E-mail| Texto | Não | aaaaaa@aaaaa.aaa
Data de nascimento| Data | Sim | 00/00/0000
Sexo|Texto|Sim|M/F
RG|Número|Sim| - 
RG/Órgão|Texto|Sim| - 
RG/UF | Texto | Sim | AA
CPF|Número|Sim| 000.000.000-00

##### Campos de cadastro de profissional (Dados Complementares)
Campo| Formato| Obrigatório | Padrão
-----------|----------------|-----------------|---------------------- 
Nacionalidade|Texto|Sim| Brasileira/Bras. Nascido Exterior/Estrangeira
Naturalidade|Texto|Sim| -
UF | Texto | Sim | AA
Cor/Raça|Texto|Sim|Branco/Pardo/Negro/Amarelo/Indigeno/Não Declarado
PIS/PASEP|Texto|Não| -
Emissão|Texto|Não| -
Titulo Eleitoral|Numero|Não| -
Zona/Seção|Numero|Não| -
Estado Civil|Texto|Sim|Solteiro/Casado
Nome Do Conjuge|Texto|Não| - 
Nome Do Pai|Texto|Não| -
Nome Da Mãe|Texto|Não| -

##### Campos de cadastro de profissional (Dados Acadêmicos)
Campo| Formato| Obrigatório | Padrão
-----------|----------------|-----------------|---------------------- 
Escolaridade|Texto|Sim| -
Curso|Texto|Não|-
Licenciatura|Texto|Sim|Sim/Não
Instituição|Texto|Não| -
Pós Graduação|Texto|Sim|Nenhum/Especialização/Mestrado/Doutorado

##### Campos de cadastro de profissional (Atuação)
Campo| Formato| Obrigatório | Padrão
-----------|----------------|-----------------|---------------------- 
|Cargo|Texto|Sim|-
|Disciplina De Concurso|Texto|Sim|-
|Função|Texto|Sim|-

##### Campos de cadastro de profissional (Carga Horária[Matutino])
Campo| Formato| Obrigatório | Padrão
-----------|----------------|-----------------|---------------------- 
|Entrada|Time|Sim|-
|Saida|Time|Sim|-
|COPI Externa|Texto|Sim|-

##### Campos de cadastro de profissional (Carga Horária[Vespertino])
Campo| Formato| Obrigatório | Padrão
-----------|----------------|-----------------|---------------------- 
|Entrada|Time|Sim|-
|Saida|Time|Sim|-
|COPI Externa|Texto|Sim|-
