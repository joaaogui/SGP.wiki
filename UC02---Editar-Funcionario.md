# UC02 - Editar Funcionário

### 1. Descrição

Esse caso de uso permite que o técnico administrativo edite o cadastro de um funcionário no sistema, para que corrija e/ou altere algum dado.

### 2. Atores

Técnico Administrativo

### 3. Pré-Condições

* Deve existir pelo menos um funcionário cadastrado no sistema.
* O Técnico Administrativo deve ter localizado o funcionário.
* O Técnico Administrativo deve estar na página referente ao funcionário.

### 4. Fluxo Básico(FB)

 **4.1** O Técnico Administrativo seleciona a opção de editar cadastro encontrada no canto inferior direito da Tela, checar [[Prototipos]]. 

 **4.2** O sistema solicita o preenchimento dos campos que necessitam edição.
 
 **4.3** O Técnico Administrativo preenche os campos e solicita a confirmação das edições

 **4.4** O sistema realiza a validação dos dados preenchidos. [RN01] [FE01] 

 **4.5** O sistema realiza a edição dos dados do funcionário.

 **4.6** O caso de uso é encerrado

### 5. Fluxo Alternativo

Não Se Aplica.

### 6. Fluxo De Exceção

FE01 - Campos para cadastro de funcionário foram preenchidos incorretamente

Este fluxo pode ser chamado nos passos: Passo 4 do Fluxo Básico

 1. O sistema encontra algum erro na validação dos dados.
 2. O sistema apresenta uma mensagem de erro. [ME01]
 3. O caso de uso retorna ao fluxo de origem.

### 7. Pós-Condições

Um funcionário pode ou não ter seus dados alterados no banco de dados.

### 8. Mensagens

**8.1** ME01 - “Campos preenchidos incorretamente”

### 9. Regras de Negócio

* RN 01
[[Regras-de-negócio#campos-de-cadastro-de-profissional-dados-funcionais]]