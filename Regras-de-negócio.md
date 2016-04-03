
Data|Versão|Descrição|Autor
-----|------|---------|-------
29/03/2016|1.0|Criação do documento|João Guilherme
30/03/2016|1.1|Adicionando Regras De Evento|João Guilherme
31/03/2016|1.2|Corrigindo campos de cadastro de profissional|João Guilherme
03/04/2016|1.3|Adicionando Regras para folha de ponto|João Guilherme

## 1. Introdução

Este documento define as Regras de Negócios aplicáveis ao negócio.Regras referentes ao Sistema De Gerenciamento De Pessoal (SGP).

### 1.1 Finalidade

O documento agrupará todas as regras do CE aplicáveis ao projeto, a fim de guiar o andamento do projeto pelos desenvolvedores.

### 1.2 Referências

Documento de Visão

### 1.3 Visão Geral

Este documento apresenta todas as regras de negócio que devem compor o produto e elas estão divididas em categorias que compõem o sistema.

## 2. Definições

Aqui se encontram todas as regras de negócio do sistema, serão divididas pelas áreas que afetam e cada regra terá como RMXX, sendo "XX" o número da mesma.

### 2.1 Profissionais

Regra | Descrição
----|----
RN01|Os profissionais cadastrados devem ter todos os dados obrigatórios contidos nas áreas de Dados Funcionais, Dados Complementares, Dados Acadêmicos e Atuação
RN02|Depois de cadastrado a matricula não poderá ser alterada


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

### 2.2 Eventos

Regra | Descrição
----|----
RN03|No caso de o evento ser **Abono Anual**, só podem ser lançados 5 por ano para cada profissional
RN04|Em caso de o evento ser **Atestado Médico**, ele só pode ter duração de no máximo 3 dias e só poderá ser lançado 1 vez a cada bimestre
RN05|Devem estar disponíveis para lançamento todos os eventos presentes abaixo no tópico **Lista De Eventos** 

#### 2.2.1 Lista De Eventos

* Abono Anual
* Adicional Noturno Administrativo
* Adicional Noturno Professor
* Afastamento para Tribunal do Juri
* Afastamento Serv. Eleitoral (TRE)
* Atestado Comparecimento
* Atestado Medico
* Dispensa de Ponto para Doaçao de Sangue
* Exame Preventivo - LEI 840
* Falta
* Falta Por Paralisaçao
* Férias
* Horas Nao Trabalhadas
* LG - Licença Gestante
* Licença Gala
* Licença Nojo
* Licença Paternidade
* Licença por Acidente em Serviço
* Licença Adotante
* Licença de Acompanhamento de Pessoa Doente na Família (ate 6 meses)
* Licença de Acompanhamento de Pessoa Doente na Família (mais de  6 meses)
* Licença Premio por assiduidade
* Licença para Tratamento de Saude
* Ponto facultativo
* Recesso



##### Campos para lançamento de evento
Campo| Formato| Obrigatório | Padrão
-----------|----------------|-----------------|---------------------- 
Tipo|Texto|Sim|Individual/Carreira Magistério/Carreira Assistência/Todos
Matricula|Número|Sim| - 
Data Inicial|Data|Sim| - 
Data Final|Data|Sim| -

### 2.3 Folha De Ponto


Regra | Descrição
----|----
RN06|A folha de ponto deve ter restrições de assinatura aos sábados e domingos.
RN07|Caso ocorra paralisação, o evento lançado será "Falta por paralisação", e quando houver a reposição deve estar presente um aviso indicando a qual data essa reposição é referente.