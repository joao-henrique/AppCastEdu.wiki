##1. Introdução
Esse documento tem por objetivo	definir as regras de negócio cabíveis ao negócio.

##2. Definições
Nessa seção, estão descritas as regras de negócio. Caso necessário, as regras de negócio serão reunidas em grupos, para melhor entendimento.

###<a name="rn01"></a>2.1 Regra de negócio 01
Essa regra de negócio define as informações necessárias para que usuário seja cadastrado no sistema e a validação dessas informações.

A tabela a seguir apresenta os campos e as validações necessárias.

Campo|Formato|Valores|Obrigatoriedade|Unicidade
-----|-------|-------|---------------|---------
ID|-|Automático e não editável|Sim|Sim
Nome|-|-|Sim|Não
Email|-|-|Sim|Sim
Gênero|-|Masculino, Feminino,Outro|Sim|Não
Senha|-|-|Sim|Não

Tabela 1. Regra de negócio 01

###<a name="rn02"></a>2.2 Regra de negócio 02
Essa regra de negócio é uma declaração de direitos, responsabilidades e termos de uso do Contribute Blog, ela está descrita no [Documento de Responsabilidade e Termos de Uso](https://github.com/joao-henrique/AppCastEdu/wiki/Documento-de-Declara%C3%A7%C3%A3o-de-Direito-Responsabilidade-e-Termos-de-Uso)


###<a name="rn05">2.3 Regra de negócio 03

Preenchimento de formulário de identificação de informações da _Room_.

A tabela a seguir apresenta os campos a serem preenchidos.

Campo|Formato|Valores|Obrigatoriedade|Unicidade
-----|-------|-------|---------------|---------
ID Room|-|Automático e não editável|Sim|Sim
Título|-|-|Sim|Não
Data Criação|DD/MM/YYYY|Automático e não editável|Sim|Não
Categoria|-|-|Sim|Não

Tabela 2. Regra de negócio 03

###<a name="rn06">2.4 Regra de negócio 06
Preenchimento de formulário de informações do Forum.

A tabela a seguir apresenta os campos a serem preenchidos.

Campo|Formato|Valores|Obrigatoriedade|Unicidade
-----|-------|-------|---------------|---------
ID|-|Automático e não editável|Sim|Sim
Título do Forum|-|-|Sim|Não
Data Criação|DD/MM/YYYY|Automático|Sim|Não

Tabela 3. Regra de negócio 04
