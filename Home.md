**TÍTULO**

Gifty - Sistema de Controle de Listas de Presentes

**ALUNO**

Thales Cézar Castro

**ORIENTADOR**

Edécio Fernando Iepsen

**MOTIVAÇÃO/JUSTIFICATIVA**

Trata-se de um sistema que permitirá que usuários criem e administrem listas de presentes para diferentes ocasiões (por exemplo, aniversários, casamentos, formaturas, amigos secretos, natais, entre outras). Isto guiará os convidados de tais eventos a escolherem os presentes corretamente e sem risco de repetição, mas sem descartar a surpresa do que efetivamente será dado. Para concretizar esta iniciativa, far-se-á uso de linguagens voltadas à *web* (PHP, SQL, HTML, CSS, Javascript), bem como de bibliotecas e de *frameworks* (CodeIgniter, jQuery) e APIs (Correios, Buscapé e Facebook). Além disso, padrões como MVC e *Web Design* Responsivo serão observados e pretende-se construir um aplicativo Android, comunicando-se com o banco de dados via *webservice*. Será desenvolvido como Trabalho de Conclusão de Curso na graduação em Análise e Desenvolvimento de Sistemas da Faculdade de Tecnologia SENAC Pelotas. O tipo de licença é MIT.

**OBJETIVO GERAL**

Desenvolver um *software* que abarque o controle de particularidades de listas de presentes de ocasiões de variados tipos, bem como um relatório e um artigo que detalhem este desenvolvimento.

**OBJETIVOS ESPECÍFICOS**

Os objetivos específicos deste projeto detalham as diferentes metas para a concretização do objetivo geral.

- [ ] Estruturar proposta de projeto (Proposta);
- [ ] Criar e desenvolver relatório detalhando progresso do trabalho em TCC I (Relatório);
- [ ] Realizar revisão teórica para possibilitar o desenvolvimento do trabalho (Revisão Teórica);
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

**CRONOGRAMA**

O cronograma de desenvolvimento do projeto engloba em etapas todos os objetivos específicos acima descritos (todas as datas estão no ano de 2018 e são baseadas nas datas de bancas e de entregas previamente estabelecidas):

| Etapa                 | Até 30/03 | Até 11/05 | Até 24/06 | TCC II |
| --------------------- | --------- | --------- | --------- | ------ |
| Proposta              | X         |           |           |        |
| Relatório             |           | X         | X         |        |
| Revisão Teórica       |           | X         | X         |        |
| Banco de Dados        |           | X         |           |        |
| Models                |           |           | X         |        |
| Views Secundárias     |           |           | X         |        |
| Views Principais      |           |           | X         |        |
| Controllers           |           |           | X         |        |
| Artigo                |           |           |           | X      |
| Login                 |           |           |           | X      |
| Restrições            |           |           |           | X      |
| Gráficos e Relatórios |           |           |           | X      |
| Aplicativo Móvel      |           |           |           | X      |
| Revisão               |           |           |           | X      |

**REQUISITOS FUNCIONAIS**

Os requisitos funcionais abaixo enumeram as funcionalidades deste sistema.

- [ ] Cadastrar usuários
- [ ] Cadastrar endereços
- [ ] Cadastrar telefones
- [ ] Cadastrar eventos
- [ ] Cadastrar tipos de eventos
- [ ] Cadastrar itens de listas
- [ ] Cadastrar listas
- [ ] Atualizar usuários
- [ ] Atualizar endereços
- [ ] Atualizar telefones
- [ ] Atualizar eventos
- [ ] Atualizar tipos de eventos
- [ ] Atualizar itens de listas
- [ ] Atualizar listas
- [ ] Excluir usuários
- [ ] Excluir endereços
- [ ] Excluir telefones
- [ ] Excluir eventos
- [ ] Excluir tipos de eventos
- [ ] Excluir itens de listas
- [ ] Excluir listas
- [ ] Organizar amigos por nome
- [ ] Organizar amigos por data de início da amizade
- [ ] Organizar eventos por data e hora do evento
- [ ] Organizar eventos por nome de local
- [ ] Organizar eventos por título
- [ ] Organizar eventos por tipo de evento
- [ ] Organizar eventos por data limite de confirmação
- [ ] Organizar eventos por data de criação do evento
- [ ] Organizar itens de lista por nome
- [ ] Organizar itens de lista por categoria
- [ ] Organizar itens de lista por preço
- [ ] Organizar itens de lista por prioridade (ranking)
- [ ] Organizar itens de lista por data de inserção
- [ ] Vincular usuários (amizade)
- [ ] Desvincular usuários (desfazer amizade)
- [ ] Bloquear amigos
- [ ] Convidar amigos para evento
- [ ] Marcar comparecimento a evento
- [ ] Marcar item de lista como comprado
- [ ] Sortear amigo secreto
- [ ] Determinar nível de visão do evento (todos os amigos ou apenas convidados)
- [ ] Mostrar recomendações de presentes baseados em listas anteriores e interesses do usuário
- [ ] Gerar gráficos e/ou relatórios de usuários por idade
- [ ] Gerar gráficos e/ou relatórios de usuários por sexo
- [ ] Gerar gráficos e/ou relatórios de usuários por localidade (cidade e UF)
- [ ] Gerar gráficos e/ou relatórios de eventos por tipo
- [ ] Gerar gráficos e/ou relatórios de eventos por época do ano
- [ ] Gerar gráficos e/ou relatórios de listas por tipos de itens
- [ ] Gerar gráficos e/ou relatórios de itens comprados por lista

**REQUISITOS NÃO FUNCIONAIS**

Os requisitos não funcionais abaixo descrevem as restrições deste sistema quanto aos níveis de usuário e quanto à plataforma para sua execução.

* Somente Administrador de Sistema pode excluir qualquer dado do banco;
* Somente Administrador de Sistema pode cadastrar e atualizar tipos de eventos;
* Usuários não podem ter endereços de e-mail, nomes de usuários e CPFs repetidos;
* Somente usuários amigos podem ser convidados para eventos;
* Somente convidados tem acesso ao evento e à lista de presentes do evento;
* Somente usuário criador de determinado evento pode alterá-lo, bem como determinar os convidados;
* Somente usuário dono de determinada lista pode alterar os presentes vinculados a esta;
* Somente usuário dono de determinada lista de presentes não poderá visualizar os itens comprados;
* Convidados não poderão marcar comparecimento a evento após a data limite estabelecida pelo criador da lista;
* Convidados não poderão visualizar quem comprou os itens da lista (exceto os que comprou);
* Convidados não poderão marcar como comprados mais do que o número de itens máximo por usuário determinado pelo criador da lista;
* Endereços somente podem ser cadastrados via API de endereços;
* Produtos somente podem ser cadastrados via API de produtos;
* Usuários podem ter no máximo dez listas ativas;
* A área interna só será acessível após o *login* de um usuário previamente cadastrado;
* Usuários só poderão ter acesso liberado após cinco tentativas falhas de login com alteração de senha;
* O sistema executará somente em navegadores *web* e sistemas operacionais Android.

**DIAGRAMA ENTIDADE-RELACIONAMENTO**

O diagrama entidade-relacionamento projeta o banco de dados de acordo com as necessidades do sistema. Estão previstas tabelas para usuários, endereços, telefones, eventos, tipos de eventos e itens de listas. Além disso, os relacionamentos M:N geram as tabelas amizades, convidados e listas.