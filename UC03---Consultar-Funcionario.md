# UC03 - Consultar Funcionário

### 1. Descrição

Esse caso de uso permite que o técnico administrativo consulte se existe um funcionário no sistema, para que consulte algum dado referente ao mesmo.

### 2. Atores

Técnico Administrativo

### 3. Pré-Condições

* Deve existir pelo menos um funcionário cadastrado no sistema.

### 4. Fluxo Básico(FB)

 **4.1.** A página inicial do sistema apresenta as seguintes opções:

* Cadastro
* Localizar Servidor
* Lançamento
* Listagens
* Folha De Ponto

*  **4.2** O técnico administrativo escolhe a opção de localizar servidor.
*  **4.3** O sistema solicita o preenchimento do campo de pesquisa com a matricula do funcionários a ser pesquisado.
*  **4.4** O Técnico Administrativo preenche o campo de pesquisa.
*  **4.5** O sistema realiza a validação da matricula inserida. [FE01] [RN01]
*  **4.6** O sistema apresenta as opções de funcionários referentes ao funcionário pesquisado.
*  **4.7** O Técnico Administrativo seleciona o funcionário desejado.
*  **4.8** O sistema apresenta as informações do funcionário pesquisado.

### 5. Fluxo Alternativo

Não se aplica.

### 6. Fluxo De Exceção

**FE 01** - O Técnico insere dados que diferem do padrão da matricula.

Passo 5 do Fluxo Básico

 1. O sistema encontra algum erro nos dados inseridos no campo de pesquisa.
 2. O sistema apresenta uma mensagem de erro. [ME01]
 3. O caso de uso retorna ao fluxo de origem.

### 7. Pós-Condições

O técnico tem acesso ao funcionário desejado.

### 8. Mensagens

**ME 01** - Dados inseridos fora do padrão de matricula.

### 9. Regras de Negócio

**RN 01** - O padrão para matricula é 0000.000-0, composto somente por números. Porém, para a pesquisa, naõ devem ser inseridos pontos ou traços, somente numeros.