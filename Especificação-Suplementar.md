
##1. Introdução
Este documento contém a Especificação Suplementar do projeto **AppCastEdu** realizado na disciplina de Desenho de Software. 

##2. Funcionalidade
Nessa seção, estão descritos os requisitos de funcionalidade que não foram expressos nos casos de uso. 
###2.1 Requisito de Funcionalidade 01
O sistema deve impedir que usuários não autorizados tenham acesso a dados e funcionalidades restritas.
    
###2.2 Requisito de Funcionalidade 02
As senhas digitadas no sistema devem ser criptografadas.

###2.3 Requisito de Funcionalidade 03
As senhas digitadas no sistema devem ser mascaradas.

    
##3. Usabilidade
Estão descritos todos os requisitos que representam os aspectos de interface com o usuário nessa seção.
###3.1 Requisito de Usabilidade 01
O sistema deve ser fácil de aprender, de modo que o utilizador consiga utilizar todo o sistema em 48 horas de uso.

###3.2 Requisito de Usabilidade 02
O sistema deve permitir ao usuário acessar uma sala com menos de 5 cliques.

###3.3 Requisito de Usabilidade 03 
O sistema deverá ter ícones intuitivos que direcionem o uso do usuário nele. 

##4. Confiabilidade
Nessa seção, estão todos os requisitos que representam os aspectos de integridade, conformidade e inter-operabilidade do sistema.

 
##5. Desempenho
Todos os aspectos de capacidade de carga e disponibilidade do sistema do sistema estão descritos nessa seção.
###5.1 Requisito de Desempenho 01
O tempo de resposta das consultas não deve ultrapassar 5 segundos.

###5.2 Requisito de Desempenho 02
As páginas deverão ser carregadas em até 1 segundo, considerando uma conexão de 100 MB/s.

###5.3 Requisito de Desempenho 03
O sistema deve suportar 100 usuários simultâneos, e deve ser possível aumentar esse número, caso necessário.
Esse número foi obtido com base no servidor em nuvem que será utilizado,ele permite a escalabilidade seja alterada, ele conta com as seguintes configurações:
512MB RAM, 1 agente de virtualização.


##6. Suportabilidade
Nessa seção, estão descritos todos os aspectos de compatibilidade do sistema e manutenibilidade do sistema.
###6.1 Requisito de suportabilidade 01
O sistema deve ser compatível com os seguintes browsers:

Browsers|A partir da versão
--------|------------------
Google Chrome|26
Mozilla Firefox|28
Internet Explorer|9
Safari|5.0
Microsoft Edge|Primeira versão


Mobile S.O|A partir da versão
--------|------------------
Android|4.4 
iOS| 7



###6.2 Requisito de suportabilidade 02
O sistema deverá ser implantado seguindo o style guide de desenvolvimento próprio da google, encontrado em


Essa utilização tem como o principal objetivo a utilização padrões para facilitar uma eventual manutenção e evolução do código.

##7. Requisitos de implementação
Essa seção descreve a linguagem de implementação a ser utilizada e padrões obrigatórios para a implementação.

###7.1 Requisito de implementação 01
O sistema deverá ser implementado em Ruby 2.2, utilizando o framework Rails versão 4.2, além de utilizar para a versão mobile o framework Ionic 1.3.

##8. Interfaces
Esta seção define as interfaces que devem ser suportadas pelo aplicativo. Ela deve conter especificidades, protocolos, portas e endereços lógicos adequados, entre outros, para que o software possa ser desenvolvido e verificado em relação aos requisitos de interface.

###8.1 Interface de usuário
Consulte o documento de casos de uso, ele informa todas as interfaces que devem ser implementadas pelo sistema.

###8.3 Interface de Software
O sistema não requer nenhuma interface de software personalizada.
    
###8.4 Interface de Comunicação
O sistema requer interface de comunicação personalizada, para poder ser consumido pelo aplicativo desenvolvido em Ionic.
        
##9. Observações Legais, de Direitos Autorais etc
Essa seção descreve todos os avisos legais necessários e observações sobre os direitos autorais[1].

###9.1 Publicação de Conteúdo
Os usuários do sistemas estarão sujeitos à lei de direitos autorais sobre o conteúdo que eles disponibilizarão utilizando o sistema.

###9.2 Disponibilização de código            
O sistema AppCastEdu está sobre a licença MIT, segue na íntegra:
      
The MIT License (MIT) [4]

Copyright (c) [year] [fullname]

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

Basicamente a única restrição é que os créditos do autor original devem ser mantidos, portanto, ela permite o uso livre do seu código, assim a restrição adotada é para manter o aviso de copyright. 

