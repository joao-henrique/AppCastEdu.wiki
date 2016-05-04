### Descrição
O documento de arquitetura aborda o comportamento da arquitetura e como as decisões e regras de negócio impactam na arquitetura do sistema. Esse documento tem como finalidade trazer uma visão geral da arquitetura usada no sistema.


###**1. Representação da Arquitetura**


Para o desenvolvimento do AppCastEdu foi considerado o padrão arquitetural MVC (Model - View - Controller), que faz a separação da camada de dados, das regras de negócio. Possibilitando uma maior reaproveitamento de código, garantindo facilidade de Manutenção, clareza na divisão de tarefas, e sobre o aspecto da manutenção tem um código mais limpo
 
No AppCastEdu o controlador interpreta as entradas externas fornecidas pelo usuário e mapeia essas ações em comandos que são enviados para a camada Modelo ou para a camada de visualização. Uma vez que isso foi feito a modelo responde solicitações sobre seu estado e responde a instruções para mudar de estado. Por fim a camada de visualização apresenta informações aos usuários através de combinações visuais e textuais


###**2. Metas e Restrições de Arquitetura**

O AppCastEdu tem por objetivo ser um sistema que possa permitir aos usuários criar Salas de estudo em grupo assim como fóruns para debates. Por isso, o sistema deverá ser web garantindo que qualquer pessoa com acesso a internet possa utilizar o sistema. Além disso, a arquitetura do sistema deve ser implementada de modo a permitir que as informações possam ser consultadas seguindo um padrão de Restfull. 

###**3. Visão de Caso de Uso**

![](https://github.com/joao-henrique/AppCastEdu/blob/master/Imagens%20do%20projeto/Caso%20de%20Uso.png)

###**4. Visão Lógica**

Nessa seção, está descrito os elementos de design que são importantes para a arquitetura do sistema. Está descrito a organização do projeto em pacotes lógicos.

Como já dito anteriormente, a aplicação utiliza o padrão MVC(Model-View-Controller). Então, é possível organizar a aplicação em pacotes. A imagem abaixo, trás a arquitetura do sistema, as setas representam a comunicação entre os pacotes.

###5. Visão de Processos
####5.1 - Diagrama de atividade - Gerenciar Processo


###6. Visão de Implatação

O AppCastEdu é uma aplicações web, portanto necessita estar posicionado em um servidor que possa responder as requisições de outras máquinas no acesso ao software. Portanto obedecerá a regra cliente/servidor, além disso o servidor participa estabelecendo a comunicação com uma base de dados. Essa comunicação é feita através da linguagem SQL, que já é um padrão de uso da equipe durante desenvolvimentos e o padrão escolhido na definição arquitetural.


###7. Visão de Implementação(Diagrama de Classe)
![](https://github.com/joao-henrique/AppCastEdu/blob/master/Imagens%20do%20projeto/Diagrama%20de%20classe.png)

