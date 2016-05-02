# UC04 - Excluir Funcionário

### 1. Descrição

Esse caso permite que o Técnico Administrativo exclua um funcionário, para que o cadastro do mesmo possa ser excluido.

### 2. Atores

Técnico Administrativo

### 3. Pré-Condições

* Pelo menos um funcionário deve ter sido cadastrado.
* O Técnico Administrativo deve ter localizado o funcionário.
* O Técnico Administrativo deve estar na página referente ao funcionário.

### 4. Fluxo Básico(FB)

 **4.1** O Técnico Administrativo seleciona a opção de *Excluir Funcionário* encontrada no canto inferior direito da Tela, checar [[Protótipos]].

 **4.2** O sistema realiza a validação da ação performada. [RN01] [FE01]

 **4.3** O sistema apresenta a mensagem confirmando a ação. [ME01]

 **4.4** O sistema exclui o funcionário.

 **4.5** O caso de uso é terminado.

### 5. Fluxo Alternativo

Não se aplica.

### 6. Fluxo De Exceção

**FE 01**- O cadastro do funcionário desejado não se encaixa nas condições das regras de negócio

Este fluxo pode ser chamado nos passos: Passo 2 do Fluxo Básico

 **6.1.** O sistema encontra algum erro na validação dos dados. [RN01]
 **6.2.** O sistema apresenta uma mensagem de erro. [ME02] [ME03]
 **6.3.** O caso de uso é encerrado

### 7. Pós-Condições

* O cadastro do funcionário é excluído.

### 8. Mensagens

**ME 01** - "Você tem certeza que quer excluir esse funcionário."
**ME 02** - "Alguma das seguintes condições não foram cumpridas: **1.** Existe algum funcionário com mesmo nome e matricula **2.** Existe um funcionário cadastrado no mesmo dia. Não será possível excluir o funcionário."


### 9. Regras de Negócio

* **RN 01** - As seguintes condições devem ser cumpridas para ser possível excluir o funcionário. 
 **1.** Existe algum funcionário com mesmo nome e matricula 

 **2.** Existe um funcionário cadastrado no mesmo dia.