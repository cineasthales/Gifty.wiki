![Logo Senac](https://sisdia.abmes.org.br/images/logo/5000_Logo.jpg)

# Gifty - Sistema de Controle de Listas de Presentes

Projeto de Trabalho de Conclusão de Curso na graduação em Análise e Desenvolvimento de Sistemas da Faculdade de Tecnologia SENAC Pelotas, sob a licença MIT.

## Aluno

Thales Cézar Castro

## Orientador

Prof. Dr. Edécio Fernando Iepsen

## Motivação / Justificativa
A criação de listas de presentes é uma atividade comum para certos tipos de eventos particulares, como casamentos e formaturas. A grande vantagem desta prática é unir o útil ao agradável: o anfitrião ganhará produtos que realmente deseja e o convidado será guiado a escolher alguns dos itens que estarão elencados em tal documento. Portanto, é uma forma de evitar repetições, incompatibilidades e constrangimentos.

Contudo, existem limitações em tal prática, pois com frequência as listas de presentes estão vinculadas a uma loja, a uma rede ou a um _site_ específicos. Isto limita a liberdade dos convidados em pesquisarem preços melhores, já que é necessária a marcação daquilo que já foi comprado. Somando-se a isso, quando a lista encontra-se exclusivamente em um estabelecimento físico, o deslocamento até o local apenas para fazer a seleção do produto pode ser um transtorno.

O Gifty tem a proposta de ser um sistema que permita que usuários criem e administrem listas de presentes para diversos tipos de ocasiões particulares, incluindo as supracitadas, aniversários e datas comemorativas, por exemplo. Desta forma, manter-se-á o objetivo desta espécie de documento, que é o de definir com o que o convidado pode presentear, sem risco de errar ou de dar algo repetido. Além disso, há a facilidade de se realizar este processo remotamente, sendo igualmente possível descrever o evento a ser organizado, elencar os itens por uma ordem de preferência e convidar amigos a acessarem tais dados, podendo as compras serem marcadas diretamente. Isto tudo de uma maneira que o anfitrião não saiba o que efetivamente ganhará até o momento do recebimento de fato.

Também é preciso salientar que o Gifty não se limita a somente possuir a funcionalidade de administração de listas de presentes, já que o objetivo é deixar esta tarefa mais prática. Um dos recursos implantados com este fim é uma _Application Programming Interface_ (API) para resgatar dados de produtos existentes em outro sistema. Desta forma, o usuário não precisa se preocupar em definir todos os detalhes dos itens que deseja.

Outra funcionalidade inserida visando favorecer a construção das listas de presentes é um sistema de recomendação. Os motivos de sua implantação são o de ser uma ferramenta amplamente utilizada em diversas plataformas (Netflix, Spotify, Amazon, Facebook, etc.) e o de ter atualmente a característica de poder ser altamente personalizável (Adomavicius e Tuzhilin, 2005). O Gifty o estrutura por base em conteúdo, na qual, segundo os autores, o usuário visualizará itens similares aos que preferiu no passado. Isto significa que dados específicos são armazenados com esta finalidade (interesses marcados, histórico de listas e cliques em anúncios, neste caso).

Um aspecto a ser igualmente destacado é que o Gifty tem um módulo de desenvolvimento em Android. A razão para isto é que cada vez mais pessoas estão utilizando _smartphones_ e _tablets_, com mais de 3 bilhões de usuários no mundo (Lecheta, 2015). Somando-se a isto, o autor destaca que este é o sistema operacional móvel mais usado no planeta, bem como que diversos fabricantes o adotaram como padrão e contribuem para o seu crescimento. A presença de um aplicativo _mobile_ do Gifty, portanto, também é um favorecedor para o usuário, no sentido de consultar alguns dos dados igualmente acessíveis pela versão em navegadores _web_.

Por fim, é preciso apresentar de que forma o sistema manter-se-á financeiramente. Por ter características que assemelham o Gifty a uma rede social, não é conveniente o requisito de compra ou a cobrança de mensalidade. Portanto, a solução encontrada é por meio de anúncios de empresas parceiras, as quais terão acesso a gráficos e a relatórios gerados a partir das atividades dos usuários. Desta forma, poderão analisá-los para que decidam quanto à adição ou à manutenção de sua publicidade.

# Referencial Teórico

Esta porção identifica o referencial teórico para viabilizar o desenvolvimento deste projeto. Entre os tópicos a serem abordados, estão as linguagens e as tecnologias, bem como os sistemas similares.

## Linguagens e Tecnologias

O Gifty é um sistema voltado à _web_. Portanto, é desenvolvido com a utilização de diversas linguagens, incluindo: PHP para programação voltada ao servidor (PHP: Hypertext Preprocessor, 2018); mySQL como sistema gerenciador de banco de dados (MySQL, 2018); HTML para marcação de conteúdo das páginas, bem como CSS para estilização (HTML & CSS - W3C, 2018; Silva, 2015); JavaScript para programação _front-end_ (JavaScript.com, 2018), definindo o comportamento dos elementos do _site_ (Iepsen, 2018) e Java para o aplicativo móvel em Android (Android Developers, 2018).

Dentre as ferramentas adicionais, o Gifty é estruturado a partir do _framework_ CodeIgniter (CodeIgniter Web Framework, 2018). Além disso, duas bibliotecas são usadas: jQuery, visando a agilidade na feitura de algumas rotinas em JavaScript (JQuery, 2018) e FontAwesome, que conta com uma grande quantidade de ícones personalizáveis (FontAwesome, 2018). As APIs CEP República Virtual e Mercado Livre visam a agilidade e a consistência no cadastramento de endereços e de produtos, respectivamente (República Virtual, 2018; Mercado Livre Developer Center, 2018).

Vale destacar que alguns padrões de desenvolvimento são aplicados. Um deles é o _Model-View-Controller_ (MVC), que separa o projeto em três camadas distintas: controle de fluxos e carregamento de recursos (_Controllers_), modelagem de objetos (_Models_) e apresentação (_Views_), conforme Gabardo (2015), tornando a estrutura de classes mais organizada. Outra observância é o _Web Design_ Responsivo, que é o _design_ capaz de "responder" às características do dispositivo ao qual é servido, com a finalidade de se acomodar melhor à área em que acessado (_smartphone_, _tablet_, _desktop_, etc.), segundo Silva (2014).

## Sistemas Similares

De forma a comparar e a destacar os diferenciais do Gifty, foi feito um levantamento de sistemas similares, seja no geral, seja em funcionalidades específicas.

Em relação à criação de eventos no sistema, algumas particularidades do Facebook (Figura 1) são aproveitadas. Contudo, esta rede social trata esta funcionalidade de maneira genérica, enquanto que o Gifty é focado em ocasiões particulares, em que um usuário poderá receber presentes.

![Facebook](http://thalescastro.16mb.com/facebook.png)
_Figura 1 - página de criação de eventos do Facebook_

Diversos _websites_ disponibilizam a criação de listas para o usuário ter acesso centralizado aos itens que quer adquirir. Alguns tratam a funcionalidade de forma abrangente (como a Amazon, o Mercado Livre e a Livraria Saraiva), outros mais específica, sendo direcionados a casamentos (por exemplo, Americanas e Ponto Frio). O iCasei (Figura 2) é do segundo grupo e cobra uma porcentagem dos itens comprados, contudo, além do Gifty abranger qualquer evento particular, é grátis para o usuário final.

![iCasei](http://thalescastro.16mb.com/icasei.png)
_Figura 2 - página inicial do _site_ iCasei_

Há a possibilidade de estabelecimento de uma ordem de preferência (_ranking_) entre os itens da lista. A plataforma de jogos digitais Steam (Figura 3) possui funcionalidade semelhante a esta.

![Steam](http://thalescastro.16mb.com/steam.png)
_Figura 3 - lista de desejos da plataforma de jogos digitais Steam_

O Mercado Livre (Figura 4) também é um _site_ referência no sentido de que recomenda produtos a partir de buscas, de compras e de visualizações do usuário. Ou seja, o histórico e os cliques de quem visita são registrados, algo que está presente no Gifty. A plataforma Steam também traz indicações de jogos com base nestes tipos de dados.

![Mercado Livre](http://thalescastro.16mb.com/ml.png)
_Figura 4 - página inicial do Mercado Livre com recomendações_

Redes sociais _mediatracking_, como o Filmow (Figura 5), de cinema e de séries de televisão, e o Skoob, de livros, apresentam recomendações com base nas categorias dos itens. Esta é uma característica igualmente considerada na feitura do sistema de recomendação deste projeto.

![Filmow](http://thalescastro.16mb.com/filmow.png)
_Figura 5 - página de filme do _site_ Filmow com recomendações_

Segue abaixo um quadro comparativo entre o Gifty e os sistemas destacados.

| Característica                        | Facebook | iCasei | Steam | Mercado Livre | Filmow | Gifty |
| ------------------------------------- | -------- | ------ | ----- | ------------- | ------ | ----- |
| Criação de qualquer evento particular | X        |        |       |               |        | X     | 
| Listas de desejos / presentes         |          | X      | X     | X             |        | X     |
| Ordem de preferência entre os itens   |          |        | X     |               |        | X     |
| Recomendações por conteúdo            |          |        | X     | X             | X      | X     |

Portanto, mesmo que o Gifty tenha funcionalidades presentes em outras plataformas, especialmente em relação às criações de eventos e de listas, bem como no tipo de sistema de recomendação, esta base será apenas em parte, já que busca-se explorar as características elencadas na motivação/justificativa para evidenciar o diferencial.

# Objetivos

Os objetivos estão elencados de maneira a direcionar o desenvolvimento deste trabalho. Estão divididos em geral e em específicos.

## Objetivo Geral

Desenvolver um sistema _web_ com módulo _mobile_ para o controle de listas de presentes para eventos particulares de diversos tipos, baseando-se nos padrões _MVC_ e _Web Design Responsivo_, com um sistema de recomendação e uma API que visem facilitar a inclusão de produtos, bem como com gráficos e com relatórios a serem direcionados a empresas anunciantes.

## Objetivos Específicos

Os objetivos específicos deste projeto detalham as diferentes metas para a concretização do objetivo geral.

- [x] Estruturar proposta de projeto (Proposta);
- [x] Estruturar banco de dados de acordo com as necessidades do sistema (Banco de Dados);
- [x] Criar e desenvolver as _models_ para possibilitar busca, cadastro, atualização e exclusão de dados do banco (Models);
- [x] Realizar pesquisa para possibilitar o desenvolvimento do trabalho, que abranja revisão teórica, estudo de ferramentas (APIs, _frameworks_ e bibliotecas) e busca de sistemas similares (Pesquisa);
- [x] Criar e desenvolver as _views_ de conteúdos secundários e principais das páginas de Administradores de Sistema (Views Admin);
- [x] Criar e desenvolver as _controllers_ para intermediar _views_ e _models_ (Controllers);
- [x] Criar e desenvolver as rotinas relacionadas às recomendações de itens para listas (Recomendações);
- [x] Criar e desenvolver as _views_ de conteúdos secundários e principais das páginas de Usuário (Views Usuário);
- [ ] Criar e desenvolver as rotinas relacionadas ao _login_ e às restrições de acesso para usuários (Login e Restrições);
- [ ] Possibilitar a geração de gráficos e de relatórios (Gráficos e Relatórios);
- [ ] Criar e desenvolver o aplicativo móvel do sistema (Aplicativo Móvel);
- [ ] Revisar toda a implantação do projeto, realizando correções finais em _front-end_ e em _back-end_ (Revisão).

# Cronograma

O cronograma de desenvolvimento do projeto engloba em etapas todos os objetivos específicos acima descritos. Todos os prazos estão no ano de 2018 e são baseados nas datas de bancas e de entregas previamente estabelecidas.

| Etapa                 | Até 01/04 | Até 19/05 | Até 25/06 | Até 21/09 | Até 26/10 | Até 09/12 |
| --------------------- | --------- | --------- | --------- | --------- | --------- | --------- |
| Proposta              | X         |           |           |           |           |           |
| Banco de Dados        |           | X         |           |           |           |           |
| Models                |           | X         |           |           |           |           |
| Pesquisa              |           | X         | X         |           |           |           |
| Views Admin           |           | X         | X         |           |           |           |
| Controllers           |           | X         | X         |           |           |           |
| Recomendações         |           |           | X         | X         |           |           |
| Login e Restrições    |           |           | X         | X         | X         |           |
| Views Usuário         |           |           | X         | X         | X         |           |
| Gráficos e Relatórios |           |           |           |           |           | X         |
| Aplicativo Móvel      |           |           |           |           |           | X         |
| Revisão               |           |           |           |           |           | X         |

# Levantamento de Requisitos

O levamento de requisitos é a forma de elencar os recursos e as restrições que estarão presentes no sistema.

## Requisitos Funcionais

Os requisitos funcionais abaixo enumeram as funcionalidades deste sistema.

- [x] Cadastrar usuários
- [x] Cadastrar endereços
- [x] Cadastrar telefones
- [x] Cadastrar eventos
- [x] Cadastrar tipos de eventos
- [x] Cadastrar itens
- [x] Cadastrar categorias
- [x] Cadastrar empresas
- [x] Cadastrar anúncios
- [x] Cadastrar tipos de ações de usuários
- [x] Cadastrar tipos de ações de eventos
- [x] Adicionar itens à lista de presentes de evento
- [x] Alterar prioridade de itens na lista de evento
- [ ] Receber notificações por email
- [x] Fazer amizade
- [x] Desfazer amizade
- [x] Bloquear amigo
- [x] Desbloquear amigo
- [x] Convidar amigos para evento
- [x] Desfazer convite para evento
- [x] Marcar comparecimento a evento
- [x] Desmarcar comparecimento a evento
- [x] Marcar item de lista de evento como comprado
- [x] Desmarcar item de lista de evento como comprado
- [x] Registrar cliques em empresas
- [x] Registrar cliques em anúncios
- [x] Registrar _log_ de ações de usuários
- [x] Registrar _log_ de ações em eventos
- [x] Vincular interesses a usuários
- [x] Receber recomendações de itens baseadas em histórico de listas, em cliques e em interesses do usuário
- [ ] Organizar amigos por nome
- [ ] Organizar amigos por data de início da amizade
- [ ] Organizar eventos por data e hora
- [ ] Organizar eventos por local
- [ ] Organizar eventos por título
- [ ] Organizar eventos por tipo de evento
- [ ] Organizar eventos por data limite de confirmação
- [ ] Organizar itens de lista por nome
- [ ] Organizar itens de lista por categoria
- [ ] Organizar itens de lista por preço
- [ ] Organizar itens de lista por prioridade
- [ ] Organizar itens de lista por data de adição na lista
- [ ] Visualizar gráfico e/ou relatório de usuários por idade
- [ ] Visualizar gráfico e/ou relatório de usuários por sexo
- [ ] Visualizar gráfico e/ou relatório de usuários por localidade (cidade e UF)
- [ ] Visualizar gráfico e/ou relatório de eventos por tipo
- [ ] Visualizar gráfico e/ou relatório de eventos por época do ano
- [ ] Visualizar gráfico e/ou relatório de listas por tipos de itens
- [ ] Visualizar gráfico e/ou relatório de itens comprados por lista
- [ ] Visualizar gráfico e/ou relatório de cliques em anúncios de empresas por época
- [ ] Visualizar gráfico e/ou relatório de cliques em itens por empresas

## Requisitos Não Funcionais

Os requisitos não funcionais abaixo descrevem as restrições deste sistema quanto aos tipos de usuário e quanto à plataforma para a sua execução.

* Somente Administrador de Sistema pode excluir qualquer dado do banco;
* Somente Administrador de Sistema pode cadastrar e atualizar empresas;
* Somente Administrador de Sistema pode cadastrar e atualizar anúncios;
* Somente Administrador de Sistema pode cadastrar e atualizar tipos de eventos;
* Somente Administrador de Sistema pode cadastrar e atualizar categorias;
* Somente Administrador de Sistema pode cadastrar e atualizar tipos de ações de usuários;
* Somente Administrador de Sistema pode cadastrar e atualizar tipos de ações em eventos;
* Somente Administrador de Sistema pode atualizar itens;
* Usuários não podem ter endereços de e-mail, nomes de usuários e CPFs repetidos;
* Somente usuários amigos e sem bloqueio na amizade podem ser convidados para eventos;
* Somente convidados tem acesso ao evento e à lista de presentes do evento;
* Somente usuário anfitrião de evento pode alterá-lo, bem como determinar os convidados;
* Somente usuário anfitrião de evento pode adicionar itens à lista de presentes deste;
* Usuário anfitrião de evento não poderá visualizar quantos e quais dos itens da lista foram comprados;
* Convidados não poderão marcar comparecimento a evento após a data limite de confirmação estabelecida pelo anfitrião;
* Anfitrião não pode estabelecer data limite de confirmação posterior à data de realização do evento;
* Cada item de uma lista só pode ser marcado como comprado por convidado único;
* Convidados não poderão visualizar quem comprou os itens da lista de presentes (exceto os que comprou);
* Convidados não poderão marcar como comprados mais do que o número de itens máximo por usuário determinado pelo anfitrião do evento;
* Endereços somente podem ser cadastrados via API de CEP;
* Itens somente podem ser cadastrados via API de produtos;
* Usuários podem ter no máximo dez eventos ativos;
* A área interna só será acessível após o _login_ de um usuário previamente cadastrado e ativo;
* Usuários que falharam no _login_ cinco vezes seguidas só poderão ter acesso liberado novamente após alteração de senha;
* O sistema executará somente em navegadores _web_ e em sistemas operacionais Android.

# Diagramas

Os diagramas permitem uma visualização detalhada de alguns aspectos deste projeto. Aqui estão apresentados o de entidade-relacionamento e o de casos de uso.

## Diagrama Entidade-Relacionamento

O diagrama entidade-relacionamento (Figura 6) projeta o banco de dados de acordo com as necessidades deste sistema. Serão implementadas tabelas para usuários, endereços, telefones, categorias, empresas, anúncios, eventos, tipos de eventos, itens, cliques em anúncios e cliques em empresas. Além disso, os relacionamentos N:M originam as tabelas para interesses, amizades, convidados e listas. Por fim, históricos são gerados em log de usuários (associado a ações de usuários) e log de eventos (ligado a ações de eventos).

![ER Gifty](http://thalescastro.16mb.com/er8.png)
_Figura 6 - diagrama entidade-relacionamento do Gifty_

## Diagrama de Casos de Uso

O diagrama de casos de uso (Figura 7) destaca os papéis de Administrador de Sistema, Usuário, Anfitrião e Convidado, bem como quais recursos são destinados a cada um. Importante destacar que Anfitrião e Convidado são herdeiros das funcionalidades de Usuário, dependendo do evento.

![Casos de Uso Gifty](http://thalescastro.16mb.com/uc1.png)
_Figura 7 - diagrama de casos de uso do Gifty_

# Layout do Sistema

Nesta parte, são apresentados os protótipos de telas do _layout_ do sistema.

A página inicial (Figura 8) promove a ideia geral do sistema e traz formulário de login, bem como links para cadastro de usuário e para navegação externa.

![Página Inicial Gifty](http://thalescastro.16mb.com/pg-home.png)
_Figura 8 - protótipo de página inicial do Gifty_

Há uma página com o formulário de cadastro do usuário (Figura 9).

![Cadastro Usuário Gifty](http://thalescastro.16mb.com/pg-cad.png)
_Figura 9 - protótipo de página de cadastro de usuário do Gifty_

A página inicial do usuário (Figura 10) tem as notificações, bem como atalho para criação de evento/lista. A barra de navegação trará links que acessam as listas (criadas e convidadas), os amigos e as configurações do usuário, bem como o _logout_.

![Início Usuário Gifty](http://thalescastro.16mb.com/pg-user.png)
_Figura 10 - protótipo de página inicial de usuário do Gifty_

A criação de lista é dada em etapas, sendo a lista propriamente dita a última, com campo para busca de itens, com controle de posições e com sugestões do sistema de recomendação (Figura 11).

![Criação Lista Gifty](http://thalescastro.16mb.com/pg-lista.png)
_Figura 11 - protótipo de página de criação de lista do Gifty_

A _dashboard_ do administrador de sistema (Figura 12) contém os gráficos e os relatórios. Os links da barra lateral estão separados de acordo com os dados no banco.

![Dashboard Admin Gifty](http://thalescastro.16mb.com/pg-admin.png)
_Figura 12 - protótipo de _dashboard_ de administrador do Gifty_

O aplicativo móvel apresenta um resumo dos eventos que o usuário tem acesso (Figura 13).

![Android App Gifty](http://thalescastro.16mb.com/pg-cel.png)

_Figura 13 - protótipo de tela do aplicativo Android do Gifty_

# Referências

Adomavicius, G. e Tuzhilin, A. (2005), _Toward the Next Generation of Recommender Systems: A Survey of the State-of-the-Art and Possible Extensions_, http://pages.stern.nyu.edu/~atuzhili/pdf/TKDE-Paper-as-Printed.pdf, Junho.

Android Developers (2018), https://developer.android.com, Junho.

CodeIgniter Web Framework (2018), https://codeigniter.com, Junho.

FontAwesome (2018), http://fontawesome.io, Junho.

Gabardo, A. (2015), _Criando um E-Commerce com CodeIgniter_, Novatec, 1ª edição.

HTML & CSS - W3C (2018), https://www.w3.org/standards/webdesign/htmlcss, Junho.

Iepsen, E. (2018), _Lógica de Programação e Algoritmos com JavaScript_, Novatec, 1ª edição.

JavaScript.com (2018), https://www.javascript.com, Junho.

JQuery (2018), https://jquery.com, Junho.

Lecheta, R. (2015), _Google Android_, Novatec, 4ª edição.

Mercado Livre Developer Center (2018), https://developers.mercadolivre.com.br/, Junho.

PHP: Hypertext Preprocessor (2018), https://secure.php.net, Junho.

MySQL (2018), https://www.mysql.com, Junho.

República Virtual (2018), http://republicavirtual.com.br/cep, Junho.

Silva, M. (2015), _Fundamentos de HTML5 e CCS3_, Novatec, 1ª edição.

Silva, M. (2014), _Web Design Responsivo_, Novatec, 1ª edição.