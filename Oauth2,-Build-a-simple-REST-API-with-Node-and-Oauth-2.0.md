* The easiest way add a REST API is by using Sequelize to define your database schema, and Epilogue to create some REST API endpoints with near-zero boilerplate.

* The Sequelize function creates a database. This is where you 
  configure details, such as what dialect of SQL to use. For now, use 
  SQLite to get up and running quickly.

`const database = new Sequelize({`
  `dialect: 'sqlite',`
  `storage: './test.sqlite',`
  `operatorsAliases: false`
`})`
   Once you’ve created the database, you can define the schema for it 
   using database.define for each table. Create a table called parts 
   with a few useful fields to keep track of parts. By default, 
   Sequelize also automatically creates and updates id, createdAt, and 
   updatedAt fields when you create or update a row.

`const Part = database.define('parts', {`
  `partNumber: Sequelize.STRING,`
  `modelNumber: Sequelize.STRING,`
  `name: Sequelize.STRING,`
  `description: Sequelize.TEXT`
`})`

* To actually create the database, you need to run database.sync(), 
  which returns a Promise. You’ll want to wait until it’s finished 
  before starting your server.

* To avoid leaking information of your api, you can use the OAuth 2.0 
  Client Credentials Flow. This is a way of letting two servers 
  communicate with each other, without the context of a user. The two 
  servers must agree ahead of time to use a third-party authorization 
  server. Assume there are two servers, A and B, and an authorization 
  server. Server A is hosting the REST API, and Server B would like to 
  access the API.

    1. Server B sends a secret key to the authorization server to 
       prove who they are and asks for a temporary token.
    2. Server B then consumes the REST API as usual but sends the 
       token along with the request.
    3. Server A asks the authorization server for some metadata that 
       can be used to verify tokens.
    4. Server A verifies the Server B’s request.
       If it’s valid, a successful response is sent and Server B is 
       happy.
       If the token is invalid, an error message is sent instead, and 
       no sensitive information is leaked.

* Okta is a cloud service that allows developers to create, edit, and 
  securely store user accounts and user account data, and connect them 
  with one or multiple applications.





* Resources: 
    * https://developer.okta.com/blog/2018/08/21/build-secure-rest-api- 
      with-node
    * https://aaronparecki.com/oauth-2-simplified/