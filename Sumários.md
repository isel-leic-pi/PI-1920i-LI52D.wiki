- [Aula 01 - Apresentação. Linguagem JavaSCript. Introdução](#aula-01---apresenta%c3%a7%c3%a3o-linguagem-javascript-introdu%c3%a7%c3%a3o)
- [Aula 02 - Linguagem JavaScript: Variáveis e scope, tipos primitivos e objetos](#aula-02---linguagem-javascript-vari%c3%a1veis-e-scope-tipos-primitivos-e-objetos)
- [Aula 03 - Linguagem JavaScript: Arrays e Funções](#aula-03---linguagem-javascript-arrays-e-fun%c3%a7%c3%b5es)
- [Aula 04 - Linguagem JavaScript: Invocação e this em funções](#aula-04---linguagem-javascript-invoca%c3%a7%c3%a3o-e-this-em-fun%c3%a7%c3%b5es)
- [Aula 05 - Linguagem JavaScript: Protótipos de funções](#aula-05---linguagem-javascript-prot%c3%b3tipos-de-fun%c3%a7%c3%b5es)
- [Aula 06 - Node.js: Introdução](#aula-06---nodejs-introdu%c3%a7%c3%a3o)
- [Aula 07 - Node.js: Módulo fse objeto process. Criação de módulos](#aula-07---nodejs-m%c3%b3dulo-fse-objeto-process-cria%c3%a7%c3%a3o-de-m%c3%b3dulos)
- [Aula 08 - Node.js: Networking](#aula-08---nodejs-networking)
- [Aula 09 - NPM. Módulo Mocha. World Wide Web](#aula-09---npm-m%c3%b3dulo-mocha-world-wide-web)
- [Aula 10 - URIs. Protocolo HTTP (Introdução)](#aula-10---uris-protocolo-http-introdu%c3%a7%c3%a3o)
- [Aula 11 - Protocolo HTTP. Desenho de uma Web API com os princípios REST](#aula-11---protocolo-http-desenho-de-uma-web-api-com-os-princ%c3%adpios-rest)
- [Aula 12 - Participação dos alunos no Pitch Bootcamp X](#aula-12---participa%c3%a7%c3%a3o-dos-alunos-no-pitch-bootcamp-x)
- [Aula 13 - Módulos request e http. Aula prática](#aula-13---m%c3%b3dulos-request-e-http-aula-pr%c3%a1tica)
- [Aula 14 - Sugestões para a realização do tabalho prático. ElasticSearch.](#aula-14---sugest%c3%b5es-para-a-realiza%c3%a7%c3%a3o-do-tabalho-pr%c3%a1tico-elasticsearch)
- [Aula 15 - Aula prática](#aula-15---aula-pr%c3%a1tica)
- [Aula 16 - Aula prática](#aula-16---aula-pr%c3%a1tica)
- [Aula 17 - Aula prática](#aula-17---aula-pr%c3%a1tica)
- [Aula 18 - Módulo Express](#aula-18---m%c3%b3dulo-express)
- [Aula 19 - Promises](#aula-19---promises)
- [Aula 20 - Aula prática](#aula-20---aula-pr%c3%a1tica)
- [Aula 21 - Linguagem HTML](#aula-21---linguagem-html)
- [Aula 22 - Cascading Style Sheets](#aula-22---cascading-style-sheets)
- [Aula 23 - JavaScript no browser. Document Object Model](#aula-23---javascript-no-browser-document-object-model)
- [Aula 24 - Fetch, Handlebars and Single Page Applications](#aula-24---fetch-handlebars-and-single-page-applications)
- [Aula 25 - Reestruturação da aplicação cliente B4](#aula-25---reestrutura%c3%a7%c3%a3o-da-aplica%c3%a7%c3%a3o-cliente-b4)

---

# Aula 01 - Apresentação. Linguagem JavaSCript. Introdução

_11-09-2019 (20:00/23h00 - G.0.13)_

**Sumário**

- Apresentação da disciplina de Programação na Internet -- PI
- Regras de avaliação
- Bibliografia
- Documentação suplementar: [nodeschool.io](https://nodeschool.io/) e [github.com/maxogden/art-of-node](https://github.com/maxogden/art-of-node)

---

- V8 JavaScript Engine projeto open-source de uma máquina virtual da Google, parte integrante do Browser Chrome, lançado em 2008.
- **V8** como um **Ambiente Virtual de Execução** com as mesmas características de outros ambientes como JVM, ou CLR.
- Os componentes são distribuídos em código fonte JavaScript, podendo o JavaScript ter também uma perspetiva de linguagem intermédia como target de compiladores de linguagens como o Scala, Clojure, entre outras.
- O ambiente Node.js concilia a **máquina virtual V8 + modelo de distribuição e reutilização de componentes** -- **NPM** package manager

- Standard de uma linguagem de script. **ECMA – 262**

- Evolução histórica do Javascript desde o seu aparecimento em 1995 com o objetivo inicial de uma linguagem de scripting para o browser, até à versão EcmaScript 6

- Ambiente de desenvolvimento:
  - Editor e.g. Visual Code, Notepad++, InteliJ, etc.
  - Modo use strict
  - **ESLint** -- Javascript linter

---
**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/85b8626910aef0c6db09308da83b6ded81b8bc0d)

- [Node.js](https://nodejs.org/)
- [V8 wiki](https://github.com/v8/v8/wiki)
- [ECMA-262](https://www.ecma-international.org/publications/files/ECMA-ST/Ecma-262.pdf) - Especificação/norma da linguagem JavaScript (aka. ECMAScript)
- [npm](https://www.npmjs.com/)
- [nodeschool.io](https://nodeschool.io/)
- [TPC 01](TPC#tpc-01)

---

# Aula 02 - Linguagem JavaScript: Variáveis e *scope*, tipos primitivos e objetos

_13-09-2019 (12:30/14h00 - G.0.08)_

- Análise das características da linguagem de programação Javascript como: dinâmica, funcional, untyped, e interpretada.

- Scopes:
  - `let` e `const` – variáveis que **NÃO** podem ser usadas fora do bloco em que foram declaradas. _Temporal Dead Zone_
  - `var` - scope da função onde é declarada. Recomendação de **NÃO** usar.
- Sistema de tipos EcmaScript edição 6: `Object` e **Primitivos** (todos os outros que não são `Object`)
- Tipos Primitivos: `Undefined`, `Null`, `Boolean`, `Number`, `String`.
- operador `typeof` e `instanceof`
- **template strings** -- suporte para _expression interpolation_ `=>` `${expression}`

- Objetos
  - Um **objeto** em JavaScript é um contentor de pares nome-valor!
  - **Objeto Literal**: `{ prop1: valor1, prop: valor2, …}`
  - **propriedades** são membros de um objeto que armazenam valores.
  - Uma propriedade que armazena uma função é um **método**
  - 2 sintaxes para acesso a propriedades:
    - *Dot notation*: - `obj.propName`
      - Apenas pode ser usada para acesso a propriedades com nomes que são identificadores válidos
    - *Subscript notation*
      - Aceder a uma **propriedade** com nome dado por uma expressão: `obj[exp]`
      - Pode ser usada para acesso a propriedades cujo nome não é um identificador válido
      - Chamar um método com nome dado por uma expressão: `obj[exp]()`
  - Introspeção sobre objetos em Javascript  (comparação com Reflexão via .Net ou Java):
    - Enumeração sobre nomes das propriedades  de um objeto – `for(var key in objRef)`
  
---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/b54ceb72ac98f606630e8b20f4b27f4d5e3d5dff)
- [Data Structures: Chapter 4: Objects and Arrays](https://eloquentjavascript.net/04_data.html)

---

# Aula 03 - Linguagem JavaScript: _Arrays_ e Funções

_18-09-2019 (09:30/12h30 - G.0.13)_

- _Arrays_
  - Arrays literais: [“elem1”, , “elem2”] -- a posição 1 fica com o elemento undefined
  - Crescem automaticamente, como List do Java ou .Net
  - Não são tipificados, logo são heterogéneos.
  - Os elementos são obtidos por uma chave numérica, ou em string, tal como para as outras propriedades
  - A principal diferença para os objetos é que têm uma propriedade `length`.

---

- Funções
  - As funções são declaradas como literais que criam um valor função. 3 formas:
    - função sem nome - definição de função - e.g. `function () {}` (função anónima)
    - função com nome - declaração de função - e.g. `function foo()` {}
    - _arrow function_ e.g. `() => {}` (função anónima)
  - Uma função tem uma propriedade `name` que guarda o nome declarado na função.
  - Funções anónimas têm a propriedade `name` igual a _string_ vazia (`""`).
  - O nome da variável que refere uma função != da propriedade name dessa função
  - O número de argumentos, não tem que coincidir com o número de parâmetros
  - *Scope* (visibilidade) de uma função e de um bloco.
  - *Closure* de uma função:
    - Criado um novo por cada invocação da função
    - Pode ter um tempo de vida superior à execução dessa chamada à função, se ficarem acessíveis funções criadas nessa chamada

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/666dc6954966a7d95f4d1582d8e52e78937768f6)
- [Eloquent Java Script - Capítulo 3](https://eloquentjavascript.net/03_functions.html)
- [Data Structures: Chapter 4: Objects and Arrays](https://eloquentjavascript.net/04_data.html)

---

# Aula 04 - Linguagem JavaScript: Invocação e `this` em funções

_20-09-2019 (12:30/14h00 - G.0.08)_

- Todas as funções recebem dois parâmetros implícitos: `this` e `arguments`
- `arguments` é uma coleção com o mesmo comportamento de _array_ mas sem os seus métodos

- 4 formas de chamar uma função:
  1. Como uma função -- this igual ao objeto global ou `undefined` (se em modo `strict`)
  2. Como um método -- this igual ao target e.g. `target.methodName()`
  3. Como construtor -- this igual ao objeto criado e.g. `new funcName()`
  4. Através dos métodos `function.apply()` ou `function.call()`

- Função Construtora - Chamada realizada com o operador prefixo `new`
  - O operador `new` altera o significado do `this` que refere o objeto criado;
  - O construtor retorna implicitamente o novo objeto (`this`) a não ser que haja retorno explícito;
  - Função Construtora --- tem uma propriedade explícita `prototype`;
  - Utilização de `Function::call()` para chamar um construtor "base"
- Modo `strict`

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/79a97d7b415a3f90967efd60c84c9fc9c073b2e7)
- [Eloquent Java Script - Capítulo 6](https://eloquentjavascript.net/06_object.html)
- [strict mode](http://devdocs.io/javascript/strict_mode)
- [TPC 02](TPC#tpc-02)

---

# Aula 05 - Linguagem JavaScript: Protótipos de funções

_25-09-2019 (09:30/12h30 - G.0.13)_

- _Prototypes_
  - Objeto ––– `constructor` –––> função Construtora (código) ––– `prototype` –––> objeto Protótipo.
  - O protótipo tem a semântica do padrão de desenho Prototype
  - O protótipo serve de “modelo” à criação de novos objetos
  - Cada objeto tem uma propriedade implícita que refere o seu protótipo.
  - Exemplos de atualização do `prototype` e reflexo nos objetos com esse `prototype`
  - __proto__ -- !!!!Não standard!!!!!!
  - `Object.create(prototipo)` -- cria um novo objeto cujo protótipo é o parâmetro recebido

- _Properties Lookup_ (**o objeto tem precedência sobre o protótipo**)
  - Primeiro procura no objeto uma propriedade com o nome igual
  - Caso não encontre, então procura no prototype uma propriedade com esse nome
prototype chain
- Sobreposição de propriedades e comportamento do _prototype chain_
- Acesso ao protótipo de um objeto: `obj.constructor.prototype` ou `Object.getPrototypeOf(obj)`

- A maioria das funções par manipulação de _arrays_ estão no seu prototype. Exemplos de utilização: `filter`, `foreach`, `push`, `pop`, `map`

- É possível acrescentar ou alterar comportamento a um "tipo" através do seu *prototype*.

- Nas _arrow functions_ comportamento relativo ao `this` altera-se: **o `this` de uma _arrow function_ é sempre o `this` que existia no momento da definição**. Sendo assim o `this` não muda dependendo da forma como a função é chamada

---

Aula prática. Resolução do [Functional Javascript Workshop](https://github.com/timoxley/functional-javascript-workshop).

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/f30191e0601d7e21fed73eb2dcaf5e0094f55836)
- [Eloquent Java Script]
  - [Capítulo 4](https://eloquentjavascript.net/04_data.html)
  - [Capítulo 6](https://eloquentjavascript.net/06_object.html)

---

# Aula 06 - Node.js: Introdução

_27-09-2019 (12:30/14h00 - G.0.08)_

- Node.js:  Google's **V8 JavaScript engine** + **event loop** + **low-level I/O API**;
- **Event Loop** para executar **operações** (na forma de **callbacks**) quando um **evento** ocorre.
- _Felix Geisendörfer_: “everything runs in parallel except your code.”
- Vários **callbacks** podem responder a um mesmo evento, **mas só um** é executado em cada instante – **sequencialmente**.
- Os **callbacks NÃO são interrompidos por outros callbacks**, nem correm em paralelo com outros callbacks.
- Do ponto de vista da linguagem JavaScript o Node.js oferece um ambiente _single-threaded_.
- Todas as operações de I/O do Node.js podem ser executadas em paralelo e.g. ler ficheiros; pedidos HTTP,….
- As operações de I/O usam técnicas **non-blocking**.

---

Distinção entre os modelos:

- single-threaded com IO bloqueante
- _multi-threaded_
- single-threaded com IO não-bloqueante assíncrono

Distinção entre modelo de chamada **síncrono** versus **assíncrono**.

- Esquematização num diagrama de sequência que evidencia a diferença entre o modelo de chamada síncrono vs assíncrono.
- Exemplo de bloqueio da thread principal Node.js
  
---

- Módulos em Node.js
  - `require(‘nome’)` -- incorpora um módulo Node na forma de um objecto.
  - **módulo** -- biblioteca Javascript que disponibiliza funcionalidades.
  - `fs = require('fs')` -- módulo _file system_

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/6d77dddc150fcd79da6749ce352d3fef41a84884)
- [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  - Capítulo 1 - How Node.js Applications Work
  - Capítulo 2
    - Programming for the Node.js Event Loop
    - Reading and Writing Files Asynchronously
- [Node.js documentation](https://nodejs.org/en/docs/)
- [Módulo `fs`](https://nodejs.org/dist/latest-v11.x/docs/api/fs.html)

---

# Aula 07 - Node.js: Módulo `fs`e objeto `process`. Criação de módulos

_02-10-2019 (09:30/12h30 - G.0.13)_

- Módulo `fs` - Monitorização de atividade no *filesystem*
- `process.argv` - _arguments vector_ -- argumentos da linha de comando.
- **Idiomatic Node.js callback convention** -- `(err, data) => void`:
  - Sucesso: `err` é `null` ou `undefined`
  - Falha: `err` tem um objeto `Error`
- Definição de um módulo en Node.js
  - É exportado o que estiver em `module.exports`
  - Esta propriedade é iniciada com um objeto vazio.
  - Podem ser acrescentadas propriedades a esse objeto: Exº `module.exports.prop1 = ...`
  - O objeto pode ser substituído por um novo: Exº `module.exports = ...`
  - É comum módulos retornarem um objeto função: Exº `module.exports = function() { }`

- Módulo `events`
  - Classe de objetos `EventEmitter`
  - Módulo retorna uma função construtora.

---

- Exemplo prático:
  - Implementação de uma aplicação monitoriza alterações a uma *path* (ficheiro ou diretoria)
  - Criação do um módulo com a funcionalidade de monitorização de uma *path* (`monitoring-fs.js`) e o módulo principal usa esse módulo
    - Implementação da notificação através de *callback*
    - Implementação da notificação através de um `EventEmitter`

---

**Recursos**

- [Código da aula]
  - [Commit1](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/7a18fcdc57469e312a9115d3b3d716d05ac2d5c0)
  - [Commit2](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/d998af1a0298ca5ada5f733e57e0c4d887c08748)
  - [Commit3](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/11c972067aaf49ff3eee5a70340c11a786f44db7)
  - [Commit4](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/90c3061fbac07a5d0d0e39e1d1b92c806505a4a8)
  - [Commit5](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/c5f7b5c09c3110229c8c65608f7da0a59a7e1a53)
  - [Commit6](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/50c50f5aa952e2182ce5e6a09c0cc2a2192da560)
- [Módulo `fs`](https://nodejs.org/dist/latest-v11.x/docs/api/fs.html)
- [Objeto `Process`](https://nodejs.org/dist/latest-v11.x/docs/api/process.html#process_process)
- [Módulos em node.js](https://nodejs.org/dist/latest-v11.x/docs/api/modules.html)
- [Módulo Events](https://nodejs.org/api/events.html)
- [TPC 03](TPC#tpc-03)

---

# Aula 08 - Node.js: Networking

_04-10-2019 (12:30/14h00 - G.0.08)_

- Serviços de Rede: 1) **ligam** _endpoints_ e 2) **transmitem** dados entre os endpoints.
- Serviços Socket TCP, servidor - cliente:
  - servidor - _bind_ num porto com número.
  - clientes - _connect_ ao porto do servidor.  
- _Networking_, modulo `require(‘net’)`
  - `server = require(‘net’).createServer(socket => void )`
  - `server.listen(port)` -- vincula o port especificado
  - `net.Socket` e `net.Server` são do tipo `EventEmitter` e permitem escutar nos eventos. e.g. `socket.on('close', () => void)`
- Ex: Implementação do [TPC 03](TPC#tpc-03): servidor envia ao cliente notificações alterações sobre um ficheiro ou diretoria, utilizando o módulo desenvolvido na aula anterior.
  - Implementação do servidor e cliente de teste a partir de uma consola com **telnet**
    - Registo nos eventos
      - do socket servidor (`net.Server`): `listen`, `connection` e `error`
      - do socket (`net.Socket`): `error`, `close`
  - Implementação de um cliente que se liga à aplicação servidora e mostra na consola os *strings* recebidas
    - Criação do socket: `new net.Socket()`
    - Ligação: `socket.connect()`
      - Registo nos eventos: `connect` e `data

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/07c184df6249e0d3dad374eb6fb6859f8f0fae61)
- [Módulo `net`](https://nodejs.org/dist/latest-v11.x/docs/api/net.html)
- [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  - Capítulo 3 - Listening for Socket Connections

---

# Aula 09 - NPM. Módulo Mocha. World Wide Web

_09-10-2019 (09:30/12h30 - G.0.13)_

- Node Package Manager (`npm`)
  - É constituído por 3 componentes:
    - [website](https://npmjs.com/)
    - [Command Line Interface (CLI)](https://docs.npmjs.com/cli/npm)
    - [Registry](https://docs.npmjs.com/misc/registry)
  - npm CLI
    - `npm init` - Cria um ficheiro package.json
    - `npm install leftpad` - instala a última versão do modulo `leftpad`
    - `npm install mocha --save-dev --save-exact` - instala o módulo `mocha` como dependência de desenvolvimento e grava a versão exata.

---

- Testes unitários com a framework Mocha
  - Asserts using Node.js builtin `assert` module.
  - Asserts using the Chai expect/should style
  
---

- _World Wide Web_
  - Perspetiva Histórica
  - Princípios da _World Wide Web_
    - Identificação - URI
    - Interação - HTTP
    - Formatos - HTML, Json, Texto, etc.
  
---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/8e2bdcf7410c6ec2d2bc7515ed42d849c8c48e78)
- [TPC 04](TPC#tpc-04)
- [Mocha](https://mochajs.org/)
- [Chai Expect/Should assertions](https://www.chaijs.com/api/bdd/)
- [Information Management: A Proposal](https://www.w3.org/History/1989/proposal.html)
- [Architecture of the World Wide Web, Volume One](https://www.w3.org/TR/webarch/)

---

# Aula 10 - URIs. Protocolo HTTP (Introdução)

_11-10-2019 (12:30/14h00 - G.0.08)_

- URI (Uniform Resource Identifier) - Identificador único de um recurso
  - URN (Uniform Resource Name) - Identifica o recurso por nome
  - URL ( Uniform Resource Locator) - Identifica o recurso indicando a forma de acesso e a sua localização

- URL
  - Sintaxe:

  ``` url

  URL = scheme:[//[userinfo@]host[:port]]path[?query][#fragment]

  ```

---

- HTTP (_Hypertext Transfer Protocol_)
  - Características do HTTP:
    - nível aplicacional
    - **_stateless_**
    - pedido-resposta
    - o protocolo subjacente deve suportar entrega fiável – e.g. TCP.
  - Sintaxe de um pedido HTTP:
    `<Request Line>\r\n`
    `[<HeaderFields>\r\n]+`
    `\r\n`
    - `Request Line: <RequestMethod> <Uri> <HttpVersion>`
      - RequestMethod: 'GET´| ´POST` | `PUT` | `DELETE`, ...
      - Uri: Uri absoluto para o recurso ou apenas a componente da _path_ e seguintes
      - HTTP/1.1
    - HeaderFields: Pares `<Name>: <Value>`
      - Headers pedido: _Host_, _Accept_, Cookie, etc
      - Headers resposta: _Server_, _Set-Cookie_, _Cache-Control_
      - Headers entidade (podem ser usados nos pedidos e respostas): _Content-Type_, _Content-Length_, _Content_Encoding_
    - Corpo da pedido (aka. *body* or *payload*), caso exista

- Sintaxe de uma resposta HTTP:
  - `Response Line: <HttpVersion> <StatusCode> <StatusMessage>`
  - `[<HeaderFields>\r\n]+`
  - Corpo da resposta (aka. *body* or *payload*), caso exista

- Pedidos e resposta HTTP via _telnet_:
  
``` http
    > set crlf
    > open www.example.com 80
    > PRES ENTER
    > GET / HTTP/1.1
    > Host: www.example.com
    > duas vezes CRLF

    HTTP/1.1 303 See Other
    Content-Type: text/html; charset=UTF-8
    Location: https://www.isel.pt/
    Server: Microsoft-IIS/8.5
    Date: Fri, 29 Mar 2019 19:01:20 GMT
    Connection: close
    Content-Length: 143

    <head><title>Document Moved</title></head>
    <body><h1>Object Moved</h1>This document may be found <a HREF="https://www.isel.pt/">here</    a></body>
```

- Demonstração de pedidos e resposta HTTP via _curl_, _browser_ e Postman;

---

**Recursos**

- [Information Management: A Proposal](https://www.w3.org/History/1989/proposal.html)
- [Architecture of the World Wide Web, Volume One](https://www.w3.org/TR/webarch/)
- [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier)
- [URL](https://en.wikipedia.org/wiki/URL)
- [URI Schemes @ IANA](https://www.iana.org/assignments/uri-schemes/uri-schemes.xhtml)

---

# Aula 11 - Protocolo HTTP. Desenho de uma Web API com os princípios REST

_16-10-2019 (09:30/12h30 - G.0.13)_

- Gamas de códigos de estado HTTP:
  - 1xx - Resposta informativa
    - Mais relevantes: 100
  - 2xx - Sucesso
    - Mais relevantes: 200 e 201
  - 3xx - Redirecionamento
    - Mais relevantes: 301 e 302
  - 4xx - Erro de cliente
    - Mais relevantes: 400, 403 e 404
  - 500 - Erro no servidor
    - 500, 502 e 504

- Semântica do métodos HTTP (RESTFull API - baseada em HTTP + recursos identificados por URI)
  - GET - Obtenção de uma representação do recurso identificado pelo Uri do pedido
  - PUT - Criação ou atualização (total) de um recurso identificado pelo Uri do pedido
    - Permite criar o recurso quando o seu URI é conhecido antes de este existir
  - DELETE - Remoção de um recurso identificado pelo Uri do pedido
  - POST - Adição de um recurso como subordinado do recurso identificado pelo Uri do pedido
    - Forma de criar um recurso quando o URI deste não é conhecido antes de este existir

- Classificação dos métodos HTTP e conteúdo do *body*:

|Método   | Seguro   | Idempotente  | Body     |
|---------|----------|--------------|----------|
| GET     |    v     |   v          |          |
| PUT     |          |   v          |    v     |
| DELETE  |          |   v          |          |
| POST    |          |              |    v     |

- Desenho de uma API HTTP que segue os princípios REST (Representational State Transfer)
  
---

Desenho e documentação da API para a aplicação Better Book Bundle Builder (B4)

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/e516c9c0c95c2cc127e5e9156fae1629cd7fb0d1)
- [Métodos HTTP](https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html#sec9)
- [HTTP Status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)
- [REST API Tutorial](https://restfulapi.net/)
- [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  - Capítulo 7 - Developing RESTful Web Services

---

# Aula 12 - Participação dos alunos no Pitch Bootcamp X

_18-10-2019 (12:30/14h00 - G.0.08)_

Não houve aula de modo a permitir aos alunos a presença no [Pitch Bootcamp X](https://www.facebook.com/events/913116129046414/), a decorrer no ISEL.

---

# Aula 13 - Módulos `request` e `http`. Aula prática

_23-10-2019 (09:30/12h30 - G.0.13)_

- Utilização do módulo `Request` para realização de pedidos HTTP
  - Simplificação da utilização do módulo `http`
  - Utilização dos endpoints do serviço Postman Echo para teste da utilização do módulo

---

- Utilização do módulo 'http' para implementação de um servidor HTTP
  - Criação do servidor: `http.createServer()`
  - Callback invocado em cada pedido: `http.on('request', handleRequest)`
  - Acesso ao pedido: `req.url`, `req.method`, `req.headers`
  - Geração da resposta: `rsp.setHeader("Content-type", "text/plain")`, `rsp.write('SLB')`
  - Obtenção dos dados do body:
  
  ```javascript
  let data = ""
  req.on('data', chunk => data += chunk.toString())
  req.on('end', processBodyAndReply)
  ```

---

- Aula prática de apoio à realização da [1ª parte do trabalho prático](PI-1920-1-Trab-P1).

**Recursos**

- Código da aula
  - [Commit 1](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/2316c65a6ffd9b3e515b82a84b124e63e900ef1b)
  - [Commit 2](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/5ecae5a02c3cc0ebbf7b128e02bd5498f233525a)
- [Modulo Request](https://www.npmjs.com/package/request)
- [Postman Echo](https://docs.postman-echo.com)
- [Modulo http](https://nodejs.org/api/http.html)

---

# Aula 14 - Sugestões para a realização do tabalho prático. ElasticSearch.

_25-10-2019 (12:30/14h00 - G.0.08)_

- Sugestão da criação do um módulo `router` que suporta as seguintes funcionalidades () 
  - Registo dos endpoints e da função correspondente que executa a lógica associada (`router.get('/bundles/:id', booksApi.getBundle)`) 
  - Este módulo recebe também todos os pedidos http e encaminha o pedido para a função correspondente a essa rota (`const http = require('http')`)
  - No atendimento do medido enriquece os objetos `request` e `response` com membro adicionais que aixiliam o tratamento do pedido e o envio da resposta (`req.params.id`, `req.body` ou `rsp.json(obj)`).

---

- ElasticSearch - _schema-free_ + RESTful + NoSQL
- ElasticSearch - Armazena e indexa documentos JSON via HTTP
- _run_: `> elasticsearch`
- RESTFull API
- Elastic - Recursos = Documentos JSON
- Documentos JSON URI = `elastic host``/``indice``/``type`
   - `curl http://localhost:9200/_cat` -- informação do cluster
   - `curl http://localhost:9200/_cat/indices` -- listar índices
   - `curl http://localhost:9200/_all` -- detalhes de todos os índice
   - `curl http://localhost:9200/bundles` -- detalhes de um índice, e.g. `bundles`
   - `curl http://localhost:9200/bundles/_search` -- listar documentos de um índice, e.g. `bundles`
   - `curl http://localhost:9200/bundle/_doc/b1001` -- detalhes de um documento com `_id` = `b1001`
- Manipular: 
  - `curl -X PUT http://localhost:9200/bundles` -- Criar um índice, e.g. `books`
  - `curl -X DELETE http://localhost:9200/bundles/_doc/b001` -- Apagar o documento com `_id` = `b001`
  - `curl -X POST` versus `PUT` para criar um documento.

```curl
> curl -X PUT --data "@bundle1.json" -H "Content-Type: application/json" http://localhost:9200/books/book/b01
> curl -X POST --data "@bundle2.json" -H "Content-Type: application/json" http://localhost:9200/books/book
```

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/3c4e0f90cd61782e1db2a720c50865b06bff89d7)
- ElasticSearch
  - [Getting started with Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started.html)
  - [REST API](https://www.elastic.co/guide/en/elasticsearch/reference/current/rest-apis.html)

---

# Aula 15 -  Aula prática

_30-10-2019 (09:30/12h30 - G.0.13)_

- Aula prática de apoio à realização da [1ª parte do trabalho prático](PI-1920-1-Trab-P1).

---

# Aula 16 - Aula prática

_06-11-2019 (09:30/12h30 - G.0.13)_

- Esclarecimentos relativos à realização da [1ª parte do trabalho prático](PI-1920-1-Trab-P1).
- Aula prática .

---

# Aula 17 -  Aula prática

_08-11-2019 (12:30/14h00 - G.0.08)_

- Aula prática de apoio à realização da [1ª parte do trabalho prático](PI-1920-1-Trab-P1).

---

# Aula 18 - Módulo Express

_13-11-2019 (09:30/12h30 - G.0.13)_

- Módulo Express:
  - Módulo que disponibiliza uma *framework web* robusta e extensível
  - _Routing_
    - Determina como a aplicação responde a um pedido para um _endpoint_
    - Registo de rotas/_endpoints_
      - Método HTTP
      - _path_
      - _handler_ - função que é invocada quando há um pedido para a rota registada
  - Passagem de parâmetros/dados por:
    - _route parameters_
    - query-string
    - corpo do pedido
  - _Middlewares_
    - São funções que têm acesso ao objeto `Request` (`req`) e `Response` (`res`) e a função `next`, no cíclo de atendimento de um pedido HTTP.
    - função com o descritor `(req, resp, next) => void`
    - Podem realizar as seguintes tarefas:
      - Executar código
      - Alterar os objetos `Request` e `Response`
      - Terminar o pedido (enviando a resposta)
      - Invocar o _middleware_ seguinte
  
  - Acesso ao corpo do pedido HTTP `req.body`
    - É necessário um _middleware_ para cada `content-type`
    - _Built-in middlewares_
      - `express.static` - serve conteúdos estático
      - `express.json` - _parsing_ de _payloads_ JSON
      - `express.urlencoded` - _parsing_ de _URL-encoded payloads_
    - Para outros *content types* são necessários *middlewares* externos

---

- Alteração da aplicação B4 substituindo a utilização do módulo 'router' e passando a usar o 'express'

- Implementação de um middleware que mede e mostra na consola o tempo que demora o processamento de cada pedido HTTP, utilizando duas estratégias:
  - Registo no evento `finish` do objeto `Response`
  - Implementação do módulo `chelas-morgan` que disponibiliza esta funcionalidade

- Utilização do módulo ´morgan´ para informação de log para cada pedido

---

**Recursos**

- Código da aula
  - [Commit 1](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/ea837763f23cf95106d5cfbb3c9620f0b35e7bf6)
  - [Commit 2](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/e81fbc83a9ef59413df64b30e43fa2233fd86c6b)
  - [Commit 3](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/54d598a83843e86fdec2edb257a83e0159d91020)
  - [Commit 4](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/ae8a40909dcedddba3afc18772ee53ff42eb5ebc)
- [Módulo Express](http://expressjs.com/)
  - [_Middlewares_](http://expressjs.com/en/guide/writing-middleware.html)
  - [*Routing*](http://expressjs.com/en/guide/routing.html)
- [Módulo `morgan`](https://www.npmjs.com/package/morgan)
- [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  - Capítulo 7 - Developing RESTful Web Services
    - Advantages of Express
    - Serving APIs with Express

---

# Aula 19 - Promises

_15-11-2019 (12:30/14h00 - G.0.08)_

- Modelos assíncronos:
  1. _callback_ `(err, data) => {...}` -- `err` e `data` traduzem os 2 casos de _sucesso_ ou _falha_.
  2. `EventEmitters` usam dois eventos distintos `.on('error')` e `.on('data')`.
  3. `Promise` é um objecto que encapsula os dois possíveis resultados: _sucesso_ ou _falha_
  4. `async` / `await` -- semelhante ao idioma síncrono.

- Uma `Promise` pode:
  - ser concluída com sucesso (`resolved`) ou falha (`rejected`)
  - adicionar um callback a cada caso através de `.then()` ou `.catch()`
  - ter um dos 3 estados: `pending`, `resolved`, ou  `rejected`
- Interface de `Promise`
  - Função construtora: `new Promise( /* executor */ function(resolve, reject) { ... } )`
  - Criação de uma Promise resolvida: `Promise.resolve`
  - Criação de uma Promise rejeitada: `Promise.reject`
  - Criação de uma Promise que se resolve quando todas as promises passadas como argumento estiverem resolvidas: `Promise.all()` ret

- `async` / `await` -- construção da linguagem que permite ter uma chamada assíncrona, escrita num idioma semelhante ao síncrono.
  - O código que fica a seguir a um `await` é executado na continuação da Promise
  - `await`só pode ser chamado em funções `async`

- Exemplo prático
  - Modo assíncrono com callback
  - Modo assíncrono com `Promise`
  - Modelo assíncrono com `async/await`

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/ba0ca5a9aa7f2f3ac082906b4bc68e92082b7979)
- [Promise](https://devdocs.io/javascript-promise/)
- [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  - Capítulo 7
    - Simplifying Code Flows with Promises
  - Capítulo 5 - Behavior-Driven Development with Mocha and Chai

---

# Aula 20 - Aula prática

_20-11-2019 (09:30/12h30 - LS1)_

- Aula prática de apoio à realização da [2ª parte do trabalho prático](PI-1920-1-Trab-P2).

---

# Aula 21 - Linguagem HTML

_22-11-2019 (12:30/14h00 - G.0.08)_

- _Hypertext Markup Language (HTML)_
  - Define a estrutura e significado (semântica) dos documentos
  - Elementos, marcas (_Tags_) e Atributos
  - Nós de texto
  - Estrutura obrigatória de um Documento HTML:
    - `<!DOCTYPE html>`
    - `<html>`
    - `<body>`
    - `<head>`
    - `<meta charset="utf-8">`
  - _self-closing elements_: `<img>`, `<br>`, `<hr>`, etc
  - Elementos para definição da estrutura e organização semântica: `<header>`, `<section>` `<article>`, `<aside>`, `<footer>`, `<nav>` etc.
  - Elementos sem qualquer significado semântico. Apenas servem como contentores para aplicar estilo : `<div>` e `<span>`
  - Criação de _hyperlinks_: 
  
  ```html 
  <a href="http://shayhowe.com">Shay</a>
  ```

  - _Links_ absolutos e relativos

  ``` html
    <!-- Relative Url -->
    <a href="about.html">About</a>

    <!-- Absolute Url -->
    <a href="http://www.google.com/">Google</a>

  ```

---
**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/1147b708c3f3a03d02d9869d1d9661e47ae56c76)

- [Learn to Code HTML & CSS](https://learn.shayhowe.com/html-css/)
  - Capítulos 1 e 2.

---

# Aula 22 - Cascading Style Sheets

_27-11-2019 (09:30/12h30 - G.0.13)_

- _Cascading Style Sheets (CSS)_
  - Linguagem de apresentação para definir a aparência do conteúdo
  - CSS: Regra, _Selector_, _Properties_ e _Values_
  - Sintaxe: `selector { propriedade:valor; ...}`
  - Seletores simples:
    - Tipo (elemento): `p`
    - Classe: `.someClass`
    - Id: `#someId`
    - Atributos: `[attr] [attr=value] [attr~=value] [attr|=value] [attr^=value] [attr$=value] [attr*=value]`
  - Seletores Combinados
    - Descendentes: `p span`
    - Filhos: `p > span`
  - Pseudo-classes
    - `selector:pseudo-class`: `tr:nth-child(odd)` e `tr:nth-child(even)`

  - _inline_, _internal_ e _external_ styles.
  - Default styles. CSS resets e.g. Eric Meyer's reset

---

- Bootstrap
  - *Framerowk* CSS e JavaScript para construção de web sites responsivos

---
**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/142a48280e224be2e637a3ce22f487c4bc2093d5)
- [Learn to Code HTML & CSS](https://learn.shayhowe.com/html-css/)
  - Capítulos 3 e 4.
- CSS
  - [Selectors](https://devdocs.io/css/css_selectors)
  - [BoxModel](https://devdocs.io/css/css_box_model/introduction_to_the_css_box_model)
- [Css Zen Garden](http://www.csszengarden.com/)
- Bootstrap
  - [Documentação](https://getbootstrap.com/docs/4.3/getting-started/introduction/)
  - [*Layout*](https://getbootstrap.com/docs/4.3/layout/overview/) 
  - [Componentes](https://getbootstrap.com/docs/4.3/components/alerts/)

---

# Aula 23 - JavaScript no browser. Document Object Model

_29-11-2019 (12:30/14h00 - G.0.08)_

- Document Object Model (DOM)
  - Define a estrutura lógica, forma de acesso e manipulação de documentos.
  - Obter elementos. `document`: 
    - `document::getElementById()` e `document::querySelector()`
  - `document.body`
  - Propriedade DOM de manipulação de elementos: 
    - `innerHtml` -- `String` com conteúdo HTML dos elementos descendentes
    - `innerText` -- `String` com apenas com o texto (sem HTML) dos elementos descendentes
  - Registo em eventos: `node.["on" + type] = callback`
    - `onclick` - ocorre quando o utilizador clica na zona retangular que o nó ocupa
    - `onload` - ocorre quando o nó e todos os recursos dependentes são  'carregados' pelo _browser_
    - `window.onload` - ocorre quando toda a página é carregada (documento + recursos referênciados)

    - Eventos DOM
      - `Event` – _EventHandler_ and _EventListener_

    ```javascript
        interface EventTarget: Node {
            void  addEventListener(String type, EventListener listener, bool Capture/Bubble);
        }
    ```

    - Fases de propagação do evento: 
      - 1º fase de captura: percorre a árvore desde a raiz até ao nó destinatário
      - 2ª fase bubble: o inverso.

    - `node.["on" + type] = callback` - regista evento no destinatário
    - `Event.preventDefault()` - cancela a propagação do evento;
    - `Event.stopPropagation()` - cancela o comportamento por omissão do evento;

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/123b70b761ed08c234849203d95e42b7663824cf)
- DOM
  - [Introduction](https://devdocs.io/dom/document_object_model/introduction)
  - [DOM Events](https://devdocs.io/dom/document_object_model/events)
  
---

# Aula 24 - Fetch, Handlebars and Single Page Applications

_04-12-2019 (09:30/12h30 - G.0.13)_

- Fetch API
  - Interface assíncrona baseada em Promises para obter recursos da rede
  - Disponível em todos os web browsers (atuais), através da função global `fetch()` presente no objeto global
  - Utilização básica:

  ```javascript
  fetch('http://localhost:1904/bundles')
    .then(function(response) {
      return response.json();
    })
    .then(function(bundles) {
      console.log(JSON.stringify(bundles));
    });
  ```

---

- Handlebars
  - **handlebars** _semantic templates_
     1. `const handlebars = require('handlebars')`
     2. `const template = handlebars.compile(source)`
     3. `const html = template(data)`
  - `data` -- **objecto contexto** -- referência na _view_ através de `{{.}}`
  - Instruções de controlo de fluxo na _view handlebars_ : 
    - `{{#each property-array}} … {{/each}}`
    - `{{#if }} ...{{else }}`

---

- Single Page Application
  - Aplicação Web que interage com o utilizador reescrevendo o conteúdo da página corrente, em vez de carregar novas páginas do servidos (modelo de interação tradicional)
  - Vantagens:
    - Não interrompe a experiência de utilização entre páginas (estados), tornando-a semelhante às aplicações *desktop*
    - Melhor/menor utilização da rede
  - Todos os recursos (HTML, CSS e JavaSCript) são carregados com a página inicial (e única)
  - O estado corrente da página é definido pelo hash do URI da página, que é alterado em cada trasição de estado.

---

- Criação de uma SPA para a aplicação B4
  - Servidor com duas responsabilidades:
    - Atendimento dos endpoints da REST API
    - Disponibilização de recursos estáticos que serão carregados e interpretados pelo cliente Web Browser: HTML, CSS e JavaScript (de cliente)
  - Aplicação cliente:
    - Recursos presentes na pasta `public` do servidor
    - Utilização da API fetch para obter dados da API REST
    - Templates handlebars para transformar os dados obtidos em HTML
    - Registo no evento `hashchange` para reagir a alterações do estado da página.

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/492b0e8411b8e6f995a3cc2f1d75d78577f24cd8)
- [Handlebars](https://handlebarsjs.com/)
- [Fetch API](https://devdocs.io/dom/fetch_api)
  - [Utilização do Fetch](https://devdocs.io/dom/fetch_api/using_fetch)
- [Single Page Applications](https://en.wikipedia.org/wiki/Single-page_application)

---

# Aula 25 - Reestruturação da aplicação cliente B4

_06-12-2019 (12:30/14h00 - G.0.08)_

- Reestruturação da aplicação Web cliente B4 de modo a que o modo em cada estado as ações a realizar sejam:
  1. Obter dados servidos (opcional)
  2. Executar View Handlebars
  3. Alterar DOM
  4. Executar Script que depende do DOM criado em 3 (opcional)

- Reestruturação do routing de cliente que corresponde à alteração de estados da página
  - Cada rota/estado é definida por um objeto que tem 3 propriedades:
    - `fetchData`: script de obtenção de dados da REST API
    - `view`: função para execução da view com os dados obtidos do servidor e que produz a *string* HTML a inserir na página.
    - `script`: função a executar após a alteração do DOM da página (tipicamente vai registar *handlers* de eventos nos objetos DOM criados)

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/b3ff9979b1bb3cc2c8c2dfddb67162864dcba7be)
