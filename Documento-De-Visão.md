# Documento de visão

## Histórico da Revisão

Data|Versão|Descrição|Autor
-----|------|---------|-------
27/03/2016|1.0|Criação do documento|João Guilherme
28/03/2016|1.1|Preenchendo alternativas e concorrência|João Guilherme

## 1. Introdução 

Este documento tem como finalidade, definir e coletar as caracteristicas e necessidades gerais do SGP (Sistema de Gerenciamento de Pessoal). Com o foco em mostrar o problema que vai solucionar e as necessidades do usuário a serem resolvidas, o documento dá uma visão geral do sistema e fornece uma visão geral do sistema para quem o lê.

### 1.1 Objetivo

O objetivo do documento é analisar e definir necessidades e características gerais do SGP, concentrando-as em um lugar só. Concentra-se nas necessidades apontadas pelos usuários do sistema, Sendo um espelho do que deve ser o software, e podendo ser alterado durante a produção do mesmo.

### 1.2 Escopo

O SGP vem com o escopo de atender as necessidades da área administrativa, conhecida em outros lugares como RH, do Centro de Ensino 3 fundamental de brasília, com os recursos principais sendo o cadastro e manuntenção de todo o pessoal do colégio, além de lançar eventos(Abonos, férias, licenças) no nome de cada profissional, e principalmente a geração de folha de ponto ao final de cada mês. 
### 1.3 Siglas

GDF - Governo Do Distrito Federal

SGP - Sistema De Gerenciamento De Pessoal

CE - Centro De Ensino

## 2. Posicionamento

### 2.1 Descrição Do Problema

O problema de|Ineficácia na gestão de pessoal
-------------|-------------------------------------
afeta|Equipe diretiva e professores inseridos no contexto do CE
cujo impacto é|Perda de tempo hábil dos servidores e possível perda de documentos|
uma boa solução seria|Um sistema para a gerência de todo o pessoal do CE


### 2.2 Sentença de Posição do Produto

Para|Centro Educacional(Área Administrativa)
-----|------------------------------
Quem|Necessita de uma gerencia relacionada ao pessoal que trabalha no CE
O| SGP
Que|Fará a manutenção de todo o pessoal do CE, lançando eventos nos nomes dos mesmos e gerando folhas de ponto 
Ao contrário de|SISAP
Nosso produto|Será um sistema que adequará prioritariamente as necessidades do CE em questão, tendo sua interface gráfica e funcionalidades voltadas principalmente para esse cliente em questão. 

## 3. Descrições dos Envolvidos e dos Usuários

### 3.1 Resumo dos Envolvidos

Nome|Descrição|Responsabilidades
----|---------|------------------------------------------------------
Alunos de Desenho|Membros da equipe de desenvolvimento|Desenvolver o sistema, Assegurar que o sistema cumprirá com o requirido pelo cliente  
Administrativo Do CE|Usuário principal do sistema|Cliente e usuário do sistema a ser feito
Milene Serrano|Orientadora e avaliadora do projeto|Monitorar o andamento do projeto,Avaliar o projeto e o produto

### 3.2 Resumo dos Usuários

Nome|Descrição|Responsabilidades
----|---------|------------------------------------------------------
Assistente Administrativo e Apoio Técnico Administrativo|Funcionários envolvidos na área administrativa do colégio|Mesmo tendo denominações de cargo diferentes, os dois tem as mesmas responsabilidades em relação ao sistema, não havendo uma relação de hierarquia direta, em relação ao sistema.

### 3.3 Ambiente do Usuário

Os usuários utilizam o sistema em máquinas presentes no setor em que se encontra o administrativo, sendo que essas máquinas operam com windows 7. 

As funções podem ser executadas por uma pessoa por vez. hoje, as funções são feitas em papel e planilhas no word e excel.

### 3.4 Perfis dos Envolvidos

Departamento Administrativo

-|-
-----|------|
**Descrição**|Departamento que utilizará o sistema, cadastrando, incluindo eventos e gerando folha de ponto
**Tipo**|Membros da equipe de desenvolvimento
**Responsabilidades**|Responsável por executar todas as funções do sistema
**Critério De Sucesso**|Conseguir executar cadas uma das funcionalidades de forma correta, e obter, no fim do mês, a folha de ponto com todos os detalhes.
**Envolvimento**|Fornece todos os requisitos do sistema, além de dar feedbacks depois de o sistema ser implantado

### 3.5 Perfis dos Usuários

### 3.6 Principais Necessidades dos Usuários ou dos Envolvidos

Necessidade|Problema|Prioridade|Solução Atual|Soluções Propostas
-----------|--------|----------|-------------|------------------
Cadastrar e manter todos os funcionários do CE|Ineficácia no cadastro e possibilidade de erro mais alta |Alta|Software do governo e fichas de cada profissional em papel|Sistema que cadastre e mantenha os dados dos profissionais
Cadastrar Eventos|Ineficácia no cadastro e dificuldade de manter controle de todos os eventos|Alta|Lançamentos feitos em fichas de cada funcionário|Sistema no qual possa ser feito os lançamentos em nome de cada funcionário
Gerar Folha De Ponto|Folha de ponto gerada a mão, sem nenhum controle, podendo ocasionar erros|Alta|Feita a mão, com os lançamentos sendo inseridos pelo servidor|Sistema que possibilite a geração automática das folhas de ponto, já com os lançamentos de eventos inseridos na mesma
Gerar Listagens| Impossibilidade de gerar listas de acordo com a vontade do servidor|Média|Não existe|Um sistema que gere listas pré-programadas de acordo com as necessidades do cliente 



### 3.7 Alternativas e Concorrência

**SISAP** - <Inserir Sigla> Programa pago, feito por terceiros, que satisfazia a necessidade dos usuários, porém existiam muitos problemas com o software e não havia nenhuma manutenção ou contato com o desenvolvedor.

**SIGEPE** - Sistema do próprio GDF, feito especialmente para esse fim, porém, por ser um sistema muito grande, feito para todas as escolas do DF, não existe um controle total do assistente administrativo em relação ao sistema, portanto, caso ocorra um erro, ou exista alguma informação errada, existe uma burocracia muito grande para se resolver, sendo possível também que o problema não seja resolvido.

**UniversalRH** - Programa também é pago, com um preço impraticável e incoerente com as necessidades do usuário em questão.

#### 3.7.1 Tabela comparativa entre opções
     ----          |SISAP|SIGEPE|UniversalRH| **SGP**
-----------|--------|----------|-------------|------------------
Interface Intuitiva|X|X|X|✓
Manutenibilidade   |X|X|✓|✓
Pago               |✓|X|✓|X
Acesso total       |X|X|✓|✓

#### 3.7.2 Solução atual no setor

No setor administrativo do CE em questão já foi usado o SISAP, no qual o uso foi descontinuado pelo fato de ser um software pago que se tornou um fardo para a setor, que não poderia continuar existindo. Além disso, outros problemas relatados pelos usuários do sistema em questão foram:

* Interface totalmente não intuitiva, dificultando o trabalho
* O desenvolvedor do sistema não prestava suporte, ou seja, todas as vezes que foram reportados erros ou sugeridas soluções, nada foi feito.
* Software pago, e não existe suporte

Hoje é usado o SIGEPE, um sistema do próprio GDF, porém são relatados os seguintes problemas:

* Sistema depende de internet, como as quedas de internet são constantes no CE, existe uma perda muito grande de horas trabalhadas quando tais eventos ocorrem
* Sistema totalmente fechado, ou seja, não é possível editar o cadastro de um funcionário diretamente pelo sistema, sendo necessário passar por uma burocracia muito grande pela regional de ensino, muitas vezes não resolvendo o problema.

Considerando todos os defeitos dos softwares já citados, o SGP vem com a proposta de sanar esses erros em seu sistema, além de executar todas as necessidades do cliente.

 

## 4. Visão Geral Do Produto

O SGP servirá como base para o controle dos funcionários para o setor administrativo, cadastrando e mantendo todas as informações sobre os funcionários, lançando eventos , gerando folha de ponto e gerando listagens variadas.

## 5. Recursos do Produto

* 5.1 Cadastrar e manter todos os funcionários do CE - Funcionalidade que possibilita o cadastre e manutenção dos dados dos profissionais
* 5.2 Cadastrar Eventos - Recurso que diz respeito aos lançamentos dos eventos em nome de cada profissional
* 5.3 Gerar Folha De Ponto - Recurso que possibilita a geração automática das folhas de ponto, já com os lançamentos de eventos inseridos na mesma
* 5.4 Gerar Listagens - Recurso no qual se prevê que se gere listas pré-programadas de acordo com as necessidades do cliente 