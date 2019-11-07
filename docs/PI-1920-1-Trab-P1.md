<div style="text-align: center">
Instituto Superior de Engenharia de Lisboa

<div style="font-size: 80%">Licenciatura em Engenharia Informática e de Computadores</div>

Programação na Internet

Semestre de Inverno de 2019/2020 – **1ª Parte do Trabalho prático**
</div>

---

# Introdução

A avaliação da componente prática da disciplina de Programação na Internet será realizada com base na aplicação CIBORG (Chelas Internet BOaRd Games), a ser desenvolvida ao longo do semestre. A aplicação fornece acesso, através de uma interface web (hipermédia), a algumas das funcionalidades disponibilizadas pelo sítio [Board Game Atlas](https://www.boardgameatlas.com/), fazendo para esse efeito uso da sua Web API:
[https://www.boardgameatlas.com/api/docs](https://www.boardgameatlas.com/api/docs). Para viabilizar o acesso a esta API, cada grupo tem de solicitar a criação de token (client_id) para identificação da aplicação que vai desenvolver. Esse token será incluído em todos os pedidos HTTP realizados. A descrição dos passos necessários à criação deste token está [aqui](https://www.boardgameatlas.com/api/docs/apps). Note que a API é de uso livre e como tal espera-se que obedeça às [regras de boa utilização](https://www.boardgameatlas.com/api/docs/ratelimits).

O desenvolvimento será realizado de forma incremental, envolvendo necessariamente vários ciclos de refactoring do código produzido e, por isso, é fundamental que faça uso de técnicas Object-Oriented e de boas práticas de programação em geral, de modo a reduzir o esforço associado a cada ciclo.

O desenvolvimento da aplicação CIBORG é faseado em três enunciados (Parte 1, Parte 2 e Parte 3). Em cada enunciado é definida a data limite de entrega da solução, um detalhe não negociável. A entrega é realizada através da criação da tag **ParteX** no repositório GitHub do grupo, onde X corresponde ao número da parte a entregar.

Para cada funcionalidade da aplicação CIBORG deve ser definido o *endpoint* HTTP correspondente que o implementa. A descrição de todos endpoints da aplicação devem constar no wiki do repositório na forma de documentação da API (podem-se basear na documentação da Board Games Atlas API). No repositório deve ainda constar um ficheiro com o resultado da exportação da coleção Postman com os pedidos que validam a API.

Para cada funcionalidade da aplicação disponibilizado pela API, deve ser definido  o *endpoint* HTTP correspondente que o implementa. Na documentação de cada *endpoint* deve no mínimo constar: o tipo de pedido HTTP, o respetivo Uri, o formato e conteúdo do pedido (caso existe) e o formato e conteúdo resposta. Esta documentação deve constar no wiki do repositório na forma de documentação da API (podem-se basear na documentação da API Board Game Atlas). No repositório deve ainda constar um ficheiro com o resultado da exportação da coleção Postman com os pedidos que validam a API.

Resumo dos artefactos a submeter na entrega:

* Directoria node.js com a aplicação CIBORG
* Wiki com a documentação da API da aplicação CIBORG
* Projecto Postman de validação da API da aplicação CIBORG

**Data limite de entrega da 1ª parte: 11/11/2018-23h59**.

# Requisitos Funcionais

Desenvolver uma aplicação Web que disponibiliza uma Web API que segue os princípios REST, com respostas em formato Json e  que suporta as seguintes funcionalidades:

* Obter a lista dos jogos mais populares
* Pesquisar jogos pelo nome
* Gerir grupos de jogos favoritos
  * Criar grupo atribuindo-lhe um nome e descrição
  * Editar grupo, alterando o seu nome e descrição
  * Listar todos os grupos
  * Obter os detalhes de um grupo, com o seu nome, descrição e nomes dos jogos que o constituem.
  * Adicionar um jogo a um grupo
  * Remover um jogo de um grupo
  * Obter os jogos de um grupo que têm um tempo de duração máxima entre dois valores temporais (mínimo e máximo), sendo estes valores parametrizáveis no pedido. Os jogos vêm ordenados por ordem crescente do tempo de duração máxima dos jogos.

# Requisitos Não Funcionais

A aplicação devem ser desenvolvida com a tecnologia Node.js. Para o atendimento de pedidos HTTP deve ser usado o módulo [http](https://nodejs.org/api/http.html). Pare realização de pedidos, pode ser usado o módulo http ou em alternativa o módulo [request](https://www.npmjs.com/package/request).

A API Board Games Atlas é usada para obtenção de dados (consulta) sobre os jogos.

Os dados que são próprios da aplicação, que podem ser criados alteados e apagados, nomeadamente toda a gestão de grupos, devem ser guardados no índice `ciborg` da base de dados ElasticSearch.

Qualquer um dos módulos base do Node.js pode ser usado. Além destes, nesta 1ª parte do trabalho, apenas podem ser usados os seguintes módulos:

* request – Realização de pedidos HTTP
* debug – Mensagens de debug
* mocha – Testes unitários
  
Qualquer outro módulo que pretenda usar, deve ser previamente debatido e autorizado pelo respetivo docente.

Todos os pedidos PUT e POST devem enviar os seus dados no corpo do pedido (_body_) e não na _query string_. [Aqui](https://nodejs.org/en/docs/guides/anatomy-of-an-http-transaction/#request-body) pode ver como lidar com os dados do corpo do pedido HTTP usando o módulo `http`.

A aplicação servidora deve ser constituída por <u>pelo menos</u> 5 módulos Node:

* <code>ciborg-server.js</code> - ficheiro que constitui o ponto de entrada na aplicação servidora
* <code>ciborg-web-api.js</code> -  implementação dos rotas HTTP que constituem a API REST da aplicação Web
* <code>ciborg-services.js</code> - implementação da lógica de cada uma das funcionalidades da aplicação
* <code>board-games-data.js</code> - acesso à API Board Games Atlas.
* <code>ciborg-db.js</code> - acesso à BD ElasticSearch.

As dependência entre estes módulos é a seguinte:

<pre>
ciborg-server.js -> ciborg-web-api.js -> ciborg-services.js -> board-games-data.js
                                                            -> ciborg-db.js
</pre>

A metodologia de desenvolvimento da aplicação servidora deve ser a seguinte e por esta ordem:

1. Desenhar e documentar as rotas da API (tipo de pedido HTTP + URL+exemplo de conteúdo da resposta) e documentar no wiki do repositório do grupo
2. Criar uma coleção no Postman (exº CIBORG) para testar as rotas da API
3. Implementar o módulo de entrada da aplicação servidora: <code>ciborg-server.js</code>. Para este módulo não é necessário criar testes unitários, uma vez que este não deve implementar qualquer lógica que não seja receber alguns argumentos da linha de comando (configuração), registar rotas e iniciar o servidor web. Este módulo pode ir sendo construído à medida que vão sendo implementadas cada uma das rotas em CIBORG-web-api.js.
4. No módulo <code>ciborg-web-api.js</code> implementar as rotas da API, uma a uma.
   * Para cada rota implementada, utilizar os testes do Postman para verificar o correto funcionamento dessa rota.
   * Apenas passar à implementação da próxima rota quando a anterior estiver completamente implementada e testada.
   * Para cada rota criar um pedido na coleção do Postman que a valida.
   * Nesta fase da implementação do módulo <code>CIBORG-web-api.js</code> **usar dados locais (*mock* do <code>ciborg-service.js</code>)**, ou seja, os testes deve ser realizados sem acesso à API do Board Game Atlas nem ao ElasticSearch.
  
5. Implementar os serviços da aplicação no módulo ciborg-services.js.
   * Seguir uma abordagem semelhante à utilizada em ciborg-web-api.js no desenvolvimento das funcionalidades deste módulo e respetivos testes unitários.
   * À semelhança do módulo ciborg-services.js os testes unitários devem ser executados sem acesso à API do Board Games Atlas nem ao ElasticSearch (**mocks de board-games-data.js e ciborg-db.js**).
6. Implementar os módulos de acesso a dados:
   * <code>board-games-data.js</code> - acesso à API Board Games Atlas.
   * <code>CIBORG-db.js</code> - acesso à BD ElasticSearch.