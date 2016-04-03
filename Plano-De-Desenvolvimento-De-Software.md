## Histórico de Revisões

Data|Versão|Descrição|Autor
-----|------|---------|-------
02/04/2016|1.0|Criação do documento|João Guilherme

#### 1.                  Introdução

O documento agrega informações referentes ao planejamento relacionado ao SGP.

##### 1.1               Finalidade

A finalidade deste documento é definir o projeto em alguns aspectos comuns em projetos de desenvolvimento, para que todos os interessados tenham conhecimento desses aspectos em uma visão unificada.

##### 1.2               Escopo
Afim de se desenvolver esse documento, se observou:

* Definições gerais de projeto;
* Visão do Sistema. 


##### 1.3               Definições, Acrônimos e Abreviações

Consultar [Glossário](Glossário).

##### 1.4               Referências

[[Documento de Visão]]


#### 2.                  Visão Geral do Projeto
##### 2.1               Finalidade, Escopo e Objetivos do Projeto

O projeto como finalidade possibilitar a automatização e consequentemente a melhora na eficiência do controle de pessoal de um centro de ensino


##### 2.2               Suposições e Restrições

* Restrição de Prazo: O projeto, por se encontrar num contexto da matéria de Desenho, fica limitado por prazos.

##### 2.3               Produtos Liberados do Projeto

Na primeira iteração serão entregues os seguintes documentos:

**Artefatos da Fase de Concepção**

* Documento de Visão
* Especificação de Casos de Uso
* Especificação Suplementar
* Glossário
* Regras de Negócio
* Plano de Iteração
* Requisitos e Rastreabilidade
* Plano de Gerência de Configuração
* Plano De Desenvolvimento De Software

**Artefatos da Fase de Elaboração**

* Modelo de Domínio
* Contrato de Operações
* Documento de Arquitetura
* Diagrama de sequência
* Diagrama De Classes

##### 2.4               Evolução do Plano de Desenvolvimento de Software

Este documento será atualizado ao final de cada iteração.


#### 3.                  Organização do Projeto

##### 3.1               Papéis e Responsabilidades

Pessoa|Papéis
------------ | -------------|
João Guilherme| Gerente, Arquiteto, Desenvolvedor e Testador
Alex Alves|Gerente, Arquiteto, Desenvolvedor e Testador
Cristiano Costa|Gerente, Arquiteto, Desenvolvedor e Testador
Milene Serrano|StakeHolder

#### 4.                  Processo de Gerenciamento

Nessa seção estão descritos alguns tópicos em relação ao projeto, como estimativas do projeto, plano de fases, releases, marcos e iterações e também os recursos utilizados.	

##### 4.1               Estimativas do Projeto
Prazo|Data
-------|---------------|----
Data inicial:| 07/03
Data final:| 27/06

#### 4.2               Plano do Projeto

O projeto está dividido nas fases de  Concepção, Elaboração, Construção e Transição.

##### 4.2.1          Plano de Fase

Iteração|Casos de Uso|Objetivos|Data de início|Data de Fim
-------|---------------|------------------------------------------------------------------------------------------|---------|----------
1|UC001|Entregar todos os artefatos da fase de concepção e alguns da elaboração.| 07/03 | 04/04


##### 4.2.2     Releases     

Release|Características|Data
-------|---------------|----
1|Iniciar UC01- cadastrar Usuário|04/04



##### 4.2.4          Programação do Projeto

As seguintes datas definem as entregas definidas pela professora:
		
Entrega|Data
---------|-----
1º|04/04
2º|06/05
3º|30/05
4º|24/06


	
##### 4.2.5          Recursos do Projeto
 Os recursos humanos do projeto consistem em uma equipe é formada por quatro integrantes:

*  João Guilherme
*  Alex Alves
*  Cristiano Costa

Os recursos físicos serão os computadores pessoais de cada membro da equipe.

##### 4.3 Gerenciamento de configuração e ambiente
Nessa seção estão descritos os aspectos a serem monitorados e controlados no projeto.

**Gerenciamento de Configuração:**

A Gerência de configuração do projeto pode ser vista no [[Plano de Gerenciamento de Configuração]].

**Ambiente:**

* Versão do Java: Java SE 8
* IDE: Eclipse Mars 4.5
* Teste: 
   * JUnit 4

* Banco de Dados: MySQL 5.5.44
   * MySQL Connector to Java 5.1.18