# UC05 - Desativar Funcionário

### 1. Descrição

Esse caso permite que o Técnico Administrativo mande um funcionário para o passivo, _checar [[Glossário]]_, para que o cadastro do mesmo possa ser desativado.

### 2. Atores

Técnico Administrativo

### 3. Pré-Condições

* Pelo menos um funcionário deve ter sido cadastrado.
* O Técnico Administrativo deve ter localizado o funcionário.
* O Técnico Administrativo deve estar na página referente ao funcionário.

### 4. Fluxo Básico(FB)

 **4.1** O Técnico Administrativo seleciona a opção de *Mover para o passivo* encontrada no canto inferior direito da Tela, checar [[Protótipos]].

 **4.2** O sistema realiza a validação da ação performada. 

 **4.3** O sistema apresenta a mensagem confirmando a ação. 

 **4.4** O sistema move o cadastro do funcionário para o passivo.

 **4.5** O sistema apresenta a mensagem de confirmação. [ME01]

 **4.6.** O caso de uso é terminado.

### 5. Fluxo Alternativo

Não se aplica.

### 6. Fluxo De Exceção

Não se aplica.

### 7. Pós-Condições

* O cadastro do funcionário é transferido do arquivo ativo para o passivo.

### 8. Mensagens

**ME 01** - "O funcionário X foi transferido para o passivo."

### 9. Regras de Negócio

Não se aplica.