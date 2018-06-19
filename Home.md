![Logo Senac](https://sisdia.abmes.org.br/images/logo/5000_Logo.jpg)

# Dados Gerais

Projeto de Trabalho de Conclusão de Curso na graduação em Análise e Desenvolvimento de Sistemas da Faculdade de Tecnologia SENAC Pelotas, sob a licença MIT. Integrado à disciplina de código 1110205 da graduação em Ciência da Computação da Universidade Federal de Pelotas.

## Título

Gifty - Sistema de Controle de Listas de Presentes

## Aluno

Thales Cézar Castro

## Orientador

Edécio Fernando Iepsen

## Motivação / Justificativa
A criação de listas de presentes é uma atividade comum para certos tipos de eventos particulares, como casamentos e formaturas. A grande vantagem desta prática é unir o útil ao agradável: o anfitrião ganhará produtos que realmente deseja e o convidado será guiado a escolher algum(ns) dos itens que estarão elencados em tal documento. Portanto, é uma forma de evitar repetições, incompatibilidades e constrangimentos.

Contudo, existem limitações em tal prática, pois com frequência as listas de presentes estão vinculadas a uma loja, a uma rede ou a um _site_ específicos. Isto limita a liberdade dos convidados em pesquisarem preços melhores, já que é necessária a marcação daquilo que já foi comprado. Somando-se a isso, quando a lista encontra-se exclusivamente em um estabelecimento físico, o deslocamento até o local apenas para fazer a seleção do produto pode ser um transtorno.

O Gifty tem a proposta de ser um sistema que permitirá que usuários criem e administrem listas de presentes para diversos tipos de ocasiões particulares, incluindo as supracitadas, aniversários e datas comemorativas, por exemplo. Desta forma, manter-se-á o objetivo desta espécie de documento, que é o de definir o que o convidado pode entregar, sem risco de errar ou de dar algo repetido. Contudo, haverá a facilidade de isto se realizar remotamente, sendo igualmente possível descrever o evento a ser organizado, elencar os itens por uma ordem de preferência e convidar amigos a acessarem tais dados, podendo estes marcarem diretamente aquilo que comprarem. Isto tudo de uma maneira que o anfitrião não saiba o que efetivamente ganhará até o momento da entrega.

Também é preciso salientar que o Gifty visa facilitar a construção das listas de presentes, utilizando uma _Application Programming Interface_ (API) para busca de produtos. Além disso, contará com um sistema de recomendação baseado em interesses marcados e nas atividades realizadas pelo usuário. Por fim, para viabilizar a manutenção do sistema, serão implantadas áreas para apresentação de anúncios de empresas parceiras.

# Referencial Teórico

Esta porção identifica o referencial teórico para viabilizar o desenvolvimento deste projeto. Entre os tópicos a serem abordados, estão as linguagens e as tecnologias, bem como os sistemas similares.

## Linguagens e Tecnologias

O Gifty será um sistema voltado à _web_. Portanto, será desenvolvido com a utilização de diversas linguagens, incluindo: PHP (para programação _backend_); mySQL (como sistema gerenciador de banco de dados); HTML (para marcação de conteúdo das páginas); CSS (para estilização); Javascript (para programação _frontend_) e Java (para o aplicativo móvel em Android).

Dentre ferramentas adicionais, estarão presentes o _framework_ CodeIgniter (PHP) e a biblioteca jQuery (Javascript). Também serão utilizadas algumas APIs, incluindo a de CEP República Virtual e a de produtos do Buscapé.

Vale destacar que padrões de desenvolvimento serão igualmente observados. Um deles é o _Model-View-Controller_ (MVC), que baseia-se na interdependência entre classes que conectam-se com o banco de dados (_models_), que mostram a saída para o usuários (_views_) e que unem e controlam as demais (_controllers_). Outra observância é o _Web Design_ Responsivo, que objetiva a melhor acessibilidade do sistema, independentemente do dispositivo utilizado para acessá-lo.

## Sistemas Similares

* Facebook (eventos)
* Amazon, Saraiva (listas de desejos)
* iCasei, Americanas, Ponto Frio (listas de casamento)
* Steam (lista de desejos com ranking)
* Mercado Livre (listas de desejos + recomendações por histórico)
* Filmow, Skoob (recomendações por categorias)

# Objetivos

Descrição.

## Objetivo Geral

Desenvolver um *software* que abarque o controle de particularidades de listas de presentes de ocasiões de variados tipos, bem como um relatório e um artigo que detalhem este desenvolvimento.

## Objetivos Específicos

Os objetivos específicos deste projeto detalham as diferentes metas para a concretização do objetivo geral.

- [x] Estruturar proposta de projeto (Proposta);
- [x] Estruturar banco de dados de acordo com as necessidades do sistema (Banco de Dados);
- [x] Criar e desenvolver as *models* para possibilitar busca, cadastro, atualização e exclusão de dados do banco (Models);
- [ ] Realizar pesquisa para possibilitar o desenvolvimento do trabalho, que abranja revisão teórica, estudo de ferramentas (APIs, *frameworks* e bibliotecas) e busca de sistemas similares (Pesquisa);
- [ ] Criar e desenvolver relatório detalhando progresso do trabalho em TCC I (Relatório);
- [ ] Criar e desenvolver as *views* de conteúdos secundários e principais das páginas (Views);
- [ ] Criar e desenvolver as *controllers* para intermediar *views* e *models* (Controllers);
- [ ] Criar e desenvolver as rotinas relacionadas ao *login* e às restrições de acesso para usuários (Login e Restrições);
- [ ] Criar e desenvolver as rotinas relacionadas às recomendações de itens para listas (Recomendações);
- [ ] Criar e desenvolver artigo detalhando o trabalho em TCC II (Artigo);
- [ ] Possibilitar a geração de gráficos e de relatórios (Gráficos e Relatórios);
- [ ] Criar e desenvolver o aplicativo móvel do sistema (Aplicativo Móvel);
- [ ] Revisar o artigo e toda a implantação do projeto, realizando correções finais em *front-end* e em *back-end* (Revisão).

# Cronograma

O cronograma de desenvolvimento do projeto engloba em etapas todos os objetivos específicos acima descritos. Todos os prazos estão no ano de 2018 e são baseados nas datas de bancas e de entregas previamente estabelecidas. As datas de TCC II ainda serão definidas, portanto a representação, por enquanto, é por um número correspondente à banca ou à entrega da disciplina.

| Etapa                 | Até 01/04 | Até 19/05 | Até 25/06 | TCC II¹ | TCC II² | TCC II³ |
| --------------------- | --------- | --------- | --------- | ------- | ------- | ------- |
| Proposta              | X         |           |           |         |         |         |
| Banco de Dados        |           | X         |           |         |         |         |
| Models                |           | X         |           |         |         |         |
| Pesquisa              |           | X         | X         |         |         |         |
| Relatório             |           | X         | X         |         |         |         |
| Views                 |           | X         | X         |         |         |         |
| Controllers           |           | X         | X         |         |         |         |
| Login e Restrições    |           |           | X         | X       |         |         |
| Recomendações         |           |           |           | X       |         |         |
| Artigo                |           |           |           | X       | X       | X       |
| Gráficos e Relatórios |           |           |           |         | X       |         |
| Aplicativo Móvel      |           |           |           |         |         | X       |
| Revisão               |           |           |           |         |         | X       |

# Levantamento de Requisitos

Descrição.

## Requisitos Funcionais

Os requisitos funcionais abaixo enumeram as funcionalidades deste sistema.

- [x] Cadastrar usuários
- [x] Cadastrar endereços
- [x] Cadastrar telefones
- [x] Cadastrar eventos
- [ ] Cadastrar tipos de eventos
- [ ] Cadastrar itens
- [x] Cadastrar tipos de interesses
- [ ] Cadastrar empresas
- [ ] Cadastrar anúncios
- [ ] Cadastrar tipos de ações de usuários
- [ ] Cadastrar tipos de ações em eventos
- [x] Atualizar usuários
- [x] Atualizar endereços
- [x] Atualizar telefones
- [x] Atualizar eventos
- [ ] Atualizar tipos de eventos
- [ ] Atualizar itens
- [x] Atualizar tipos de interesses
- [ ] Atualizar empresas
- [ ] Atualizar anúncios
- [ ] Atualizar tipos de ações de usuários
- [ ] Atualizar tipos de ações em eventos
- [x] Excluir usuários
- [x] Excluir endereços
- [x] Excluir telefones
- [x] Excluir eventos
- [x] Excluir tipos de eventos
- [x] Excluir itens
- [x] Excluir tipos de interesses
- [x] Excluir empresas
- [x] Excluir anúncios
- [x] Excluir tipos de ações de usuários
- [x] Excluir tipos de ações em eventos
- [ ] Adicionar itens à lista de presentes de evento
- [ ] Alterar prioridade de itens na lista de evento
- [ ] Receber notificações por email
- [ ] Fazer amizade
- [ ] Desfazer amizade
- [ ] Bloquear amigo
- [ ] Desbloquear amigo
- [ ] Convidar amigos para evento
- [ ] Desfazer convite para evento
- [ ] Marcar comparecimento a evento
- [ ] Desmarcar comparecimento a evento
- [ ] Marcar item de lista de evento como comprado
- [ ] Desmarcar item de lista de evento como comprado
- [ ] Registrar cliques em empresas
- [ ] Registrar cliques em anúncios
- [ ] Registrar log de ações de usuários
- [ ] Registrar log de ações em eventos
- [x] Vincular interesses a usuários
- [ ] Receber recomendações de itens baseadas em histórico de listas, em cliques e em interesses do usuário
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
* Somente Administrador de Sistema pode cadastrar e atualizar tipos de interesses;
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
* A área interna só será acessível após o *login* de um usuário previamente cadastrado e ativo;
* Usuários que falharam no *login* cinco vezes seguidas só poderão ter acesso liberado novamente após alteração de senha;
* O sistema executará somente em navegadores *web* e em sistemas operacionais Android.

# Diagramas

Descrição.

## Diagrama Entidade-Relacionamento

O diagrama entidade-relacionamento abaixo projeta o banco de dados de acordo com as necessidades deste sistema. Estão previstas tabelas para usuários, endereços, telefones, tipos de interesses, empresas, anúncios, eventos, tipos de eventos, itens, cliques em anúncios e cliques em empresas. Além disso, os relacionamentos N:M originam as tabelas para interesses, amizades, convidados e listas. Por fim, históricos serão gerados em log de usuários (associado a ações de usuários) e log de eventos (ligado a ações de eventos).

![ER Gifty](http://thalescastro.16mb.com/er7.png)

## Diagrama de Casos de Uso

O diagrama de casos de uso a seguir destaca os papéis de Administrador de Sistema, Usuário, Anfitrião e Convidado, bem como quais recursos do sistema são destinados a cada um. Importante destacar que Anfitrião e Convidado são herdeiros das funcionalidades de Usuário, dependendo do evento.

![Casos de Uso Gifty](http://thalescastro.16mb.com/uc1.png)

# Layout do Sistema

* Página inicial
* Página de cadastro do usuário
* Página de listas (área do usuário)
* Dashboard usuário
* Página de usuários (área do admnistrador)
* Dashboard admin

# Referências

* Livro Fundamentos HTML e CSS
* Livro Web Design Responsivo
* Livro Ecommerce com CodeIgniter
* Livro Javascript prof. Edécio
* W3Schools
* Sites das linguagens / apis / frameworks / bibliotecas