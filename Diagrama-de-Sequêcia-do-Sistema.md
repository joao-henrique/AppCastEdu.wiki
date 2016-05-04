##User 

![](https://github.com/joao-henrique/AppCastEdu/blob/master/Imagens%20do%20projeto/Diagrama%20de%20Sequencia%20do%20Sistema%20-%20User.png)

##Descrição 

###**Operação:** registerUser(String name,String email, String password)

**Referências cruzadas:** Manter Usuário

**Pré-condições:** 

**Pós-condições:** Uma instância de User foi criada.


###**Operação:** likeCategory(Category category)

**Referências cruzadas:** Acessar Categoria

**Pré-condições:** 

**Pós-condições:** Será associado uma categoria ao usuário. 




###**Operação:** listCategories()

**Referências cruzadas:** Curtir Categoria

**Pré-condições:** 

**Pós-condições:** Será  listado todas categorias registradas no sistema 




###**Operação:** addForum(String tittle, String decritption,User user)

**Referências cruzadas:** Criar Forum

**Pré-condições:**  

*O usuário deve está logado 


**Pós-condições:** Será criado uma instancia de Forum, associado à sala referenciada. 



###**Operação:** makeLogin(String email, String password)

**Referências cruzadas:** Login

**Pré-condições:**  


**Pós-condições:** Será criado uma sessão para o usuário, ele poderá acessa as funcionalidades do sistema. 


###**Operação:** addUserRoom(User user)

**Referências cruzadas:** Registrar em ma sala

**Pré-condições:** O usuário deve está logado 


**Pós-condições:** Será criado uma sessão para o usuário, ele poderá acessa as funcionalidades do sistema. 









##Admin

![](https://github.com/joao-henrique/AppCastEdu/blob/master/Imagens%20do%20projeto/Diagrama%20de%20Sequ%C3%AAncia%20de%20Sistema%20-%20Admin.png)

##Descrição 

###**Operação:** deleteRoom(Room room)

**Referências cruzadas:** Excluir Sala

**Pré-condições:** 

*O usuário deve está logado

*O usuário deve selecionar previamente a instância de Room que deseja remover

**Pós-condições:** Será removido o vinculo da sala com o usuário, e essa instância será deletada. 


###**Operação:** addContributor(User user)

**Referências cruzadas:** Adicionar Colaborador

**Pré-condições:** 

*O usuário deve está logado

*O usuário deve selecionar previamente a instância de User que deseja setar como colaborador

**Pós-condições:** Será adicionado um  vinculo da sala com o usuário,dando a esse usuário status de colaborador 


###**Operação:** listRoomOwner(User user)

**Referências cruzadas:** Listar Salas Admin

**Pré-condições:** O usuário deve está logado

**Pós-condições:** Será  listado todas as salas que o usuário e admin. 








##Contributor
![](https://github.com/joao-henrique/AppCastEdu/blob/master/Imagens%20do%20projeto/Diagrama%20de%20Sequencia%20do%20Sistema%20-%20Contributor.png)


##Descrição 

###**Operação:** listRoomContributor(User user)

**Referências cruzadas:** Listar Salas Admin

**Pré-condições:** O usuário deve está logado

**Pós-condições:** Será  listado todas as salas que o usuário é colaborador. 




###**Operação:** removeForumRoom(Forum forum)

**Referências cruzadas:** Excluir Forum

**Pré-condições:** 

*O usuário deve está logado

*O usuário deve selecionar previamente a instância de Forum que deseja remover

**Pós-condições:** Será removido o vinculo do Forum com a Room, e essa instância será deletada. 


