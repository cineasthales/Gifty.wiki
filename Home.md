![Logo Senac](https://sisdia.abmes.org.br/images/logo/5000_Logo.jpg)

# Projeto

## Título

Gifty - Sistema de Controle de Listas de Presentes

## Aluno

Thales Cézar Castro

## Orientador

Edécio Fernando Iepsen

# Motivação / Justificativa

Trata-se de um sistema que permitirá que usuários criem e administrem listas de presentes para diferentes ocasiões (por exemplo, aniversários, casamentos, formaturas, natais, entre outras). Isto guiará os convidados de tais eventos a escolherem os presentes corretamente, sem risco de repetição, mas sem que o criador da lista saiba o que efetivamente ganhará. Para concretizar esta iniciativa, far-se-á uso de linguagens voltadas à *web* (PHP, SGBD mySQL, HTML, CSS, Javascript) e de bibliotecas e de *frameworks* (CodeIgniter, jQuery), bem como de APIs (CEP República Virtual, Buscapé e Facebook). Além disso, padrões como MVC e *Web Design* Responsivo serão observados e pretende-se construir parte do sistema em um aplicativo Android, comunicando-se com o banco de dados via *webservice*. Será desenvolvido como Trabalho de Conclusão de Curso na graduação em Análise e Desenvolvimento de Sistemas da Faculdade de Tecnologia SENAC Pelotas. O tipo de licença é MIT.

# Objetivos

## Objetivo Geral

Desenvolver um *software* que abarque o controle de particularidades de listas de presentes de ocasiões de variados tipos, bem como um relatório e um artigo que detalhem este desenvolvimento.

## Objetivos Específicos

Os objetivos específicos deste projeto detalham as diferentes metas para a concretização do objetivo geral.

- [x] Estruturar proposta de projeto (Proposta);
- [ ] Realizar pesquisa que abranja revisão teórica, estudo de ferramentas (APIs, Frameworks e Bibliotecas) e busca de sistemas similares para possibilitar o desenvolvimento do trabalho (Pesquisa);
- [ ] Criar e desenvolver relatório detalhando progresso do trabalho em TCC I (Relatório);
- [ ] Estruturar banco de dados de acordo com as necessidades do sistema (Banco de Dados);
- [ ] Criar e desenvolver as models para possibilitar cadastro, atualização e exclusão de dados do banco (Models);
- [ ] Criar e desenvolver as views de conteúdos secundários das páginas (Views Secundárias);
- [ ] Criar e desenvolver as views de conteúdos principais das páginas (Views Principais);
- [ ] Criar e desenvolver as controllers para intermediar views e models (Controllers);
- [ ] Criar e desenvolver artigo detalhando o trabalho em TCC II (Artigo);
- [ ] Criar a rotina básica de login (Login);
- [ ] Implantar as restrições de acesso para usuários (Restrições);
- [ ] Possibilitar a geração de gráficos e de relatórios (Gráficos e Relatórios);
- [ ] Criar e desenvolver o aplicativo móvel do sistema (Aplicativo Móvel);
- [ ] Revisar o artigo e toda a implantação do projeto, realizando correções finais em front-end e em back-end (Revisão).

# Cronograma

O cronograma de desenvolvimento do projeto engloba em etapas todos os objetivos específicos acima descritos. Todos os prazos estão no ano de 2018 e são baseados nas datas de bancas e de entregas previamente estabelecidas. As datas de TCC II ainda serão definidas, portanto a representação, por enquanto, é por um número correspondente à banca ou à entrega da disciplina.

| Etapa                 | Até 01/04 | Até 12/05 | Até 25/06 | TCC II¹ | TCC II² | TCC II³ |
| --------------------- | --------- | --------- | --------- | ------- | ------- | ------- |
| Proposta              | X         |           |           |         |         |         |
| Pesquisa              |           | X         | X         |         |         |         |
| Relatório             |           | X         | X         |         |         |         |
| Banco de Dados        |           | X         |           |         |         |         |
| Models                |           | X         |           |         |         |         |
| Views Secundárias     |           |           | X         |         |         |         |
| Views Principais      |           |           | X         |         |         |         |
| Controllers           |           |           | X         |         |         |         |
| Artigo                |           |           |           | X       | X       | X       |
| Login                 |           |           |           | X       |         |         |
| Restrições            |           |           |           | X       | X       |         |
| Gráficos e Relatórios |           |           |           |         | X       |         |
| Aplicativo Móvel      |           |           |           |         |         | X       |
| Revisão               |           |           |           |         |         | X       |

# Análise de Requisitos

## Requisitos Funcionais

Os requisitos funcionais abaixo enumeram as funcionalidades deste sistema.

- [ ] Cadastrar usuários
- [ ] Cadastrar endereços
- [ ] Cadastrar telefones
- [ ] Cadastrar eventos
- [ ] Cadastrar tipos de eventos
- [ ] Cadastrar itens de listas de presentes
- [ ] Cadastrar listas de presentes
- [ ] Cadastrar interesses
- [ ] Cadastrar empresas
- [ ] Cadastrar anúncios
- [ ] Cadastrar notificações
- [ ] Atualizar usuários
- [ ] Atualizar endereços
- [ ] Atualizar telefones
- [ ] Atualizar eventos
- [ ] Atualizar tipos de eventos
- [ ] Atualizar itens de listas de presentes
- [ ] Atualizar listas de presentes
- [ ] Atualizar interesses
- [ ] Atualizar empresas
- [ ] Atualizar anúncios
- [ ] Atualizar notificações
- [ ] Excluir usuários
- [ ] Excluir endereços
- [ ] Excluir telefones
- [ ] Excluir eventos
- [ ] Excluir tipos de eventos
- [ ] Excluir itens de listas de presentes
- [ ] Excluir listas de presentes
- [ ] Excluir interesses
- [ ] Excluir empresas
- [ ] Excluir anúncios
- [ ] Excluir notificações
- [ ] Vincular usuários (amizade)
- [ ] Desvincular usuários (desfazer amizade)
- [ ] Bloquear amigo
- [ ] Desbloquear amigo
- [ ] Organizar amigos por nome
- [ ] Organizar amigos por data de início da amizade
- [ ] Organizar eventos por data e hora do evento
- [ ] Organizar eventos por nome de local
- [ ] Organizar eventos por título do evento
- [ ] Organizar eventos por tipo de evento
- [ ] Organizar eventos por data limite de confirmação
- [ ] Organizar eventos por data de criação do evento
- [ ] Organizar itens de lista por nome
- [ ] Organizar itens de lista por categoria
- [ ] Organizar itens de lista por preço
- [ ] Organizar itens de lista por prioridade (ranking)
- [ ] Organizar itens de lista por data de inserção
- [ ] Convidar amigos para evento
- [ ] Marcar comparecimento a evento
- [ ] Marcar item de lista como comprado
- [ ] Determinar nível de visão do evento
- [ ] Registrar cliques em empresas
- [ ] Registrar cliques em anúncios
- [ ] Mostrar recomendações de itens baseadas em histórico de listas, em cliques e em interesses do usuário
- [ ] Gerar gráficos e/ou relatórios de usuários por idade
- [ ] Gerar gráficos e/ou relatórios de usuários por sexo
- [ ] Gerar gráficos e/ou relatórios de usuários por localidade (cidade e UF)
- [ ] Gerar gráficos e/ou relatórios de eventos por tipo
- [ ] Gerar gráficos e/ou relatórios de eventos por época do ano
- [ ] Gerar gráficos e/ou relatórios de listas por tipos de itens
- [ ] Gerar gráficos e/ou relatórios de itens comprados por lista
- [ ] Gerar gráficos e/ou relatórios de cliques em anúncios de empresas por época
- [ ] Gerar gráficos e/ou relatórios de cliques em itens por empresas

## Requisitos Não Funcionais

Os requisitos não funcionais abaixo descrevem as restrições deste sistema quanto aos níveis de usuário e quanto à plataforma para sua execução.

* Somente Administrador de Sistema pode excluir qualquer dado do banco;
* Somente Administrador de Sistema pode cadastrar e atualizar empresas parceiras;
* Somente Administrador de Sistema pode cadastrar e atualizar tipos de eventos;
* Somente Administrador de Sistema pode cadastrar e atualizar tipos de interesses de usuários;
* Usuários não podem ter endereços de e-mail, nomes de usuários e CPFs repetidos;
* Somente usuários amigos podem ser convidados para eventos;
* Somente convidados tem acesso ao evento e à lista de presentes do evento;
* Somente usuário criador de determinado evento pode alterá-lo, bem como determinar os convidados;
* Somente usuário criador de determinado evento pode alterar os itens vinculados à lista de presentes deste;
* Somente usuário criador de determinado evento não poderá visualizar quantos e quais dos itens foram comprados;
* Convidados não poderão marcar comparecimento a evento após a data limite estabelecida pelo criador;
* Convidados não poderão visualizar quem comprou os itens da lista (exceto os que comprou);
* Convidados não poderão marcar como comprados mais do que o número de itens máximo por usuário determinado pelo criador do evento;
* Endereços somente podem ser cadastrados via API de CEP;
* Produtos somente podem ser cadastrados via API de produtos;
* Usuários podem ter no máximo dez eventos ativos;
* Não podem ter eventos ativos do mesmo tipo de um mesmo usuário;
* A área interna só será acessível após o *login* de um usuário previamente cadastrado;
* Usuários só poderão ter acesso liberado após cinco tentativas falhas de login com alteração de senha;
* O sistema executará somente em navegadores *web* e em sistemas operacionais Android.

# Diagrama Entidade-Relacionamento

O diagrama entidade-relacionamento projeta o banco de dados de acordo com as necessidades do sistema. Estão previstas tabelas para usuários, endereços, telefones, interesses, empresas, anúncios, eventos, tipos de eventos, itens de listas, cliques em anúncios e cliques em itens. Além disso, os relacionamentos M:N geram as tabelas usuários_interesses, amizades, convidados e listas.

![ER Gifty](http://thalescastro.16mb.com/er0001.png)