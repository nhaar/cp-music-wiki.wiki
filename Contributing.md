The Club Penguin Music Wiki Engine contains backend powered by express and node.js, with frontend powered by React, Babel and Wepback, and the database powered by PostgreSQL. As such, the project requirements for contributing include:

* JavaScript in Node.js and JSX (JavaScript for React)
* SQL used by PostgreSQL
* CSS and HTML

# Setting up

First, you will need to install the following:

* Node.js
* PostgreSQL 15 (and for testing the database you can use pgAdmin)

After you have those installed, you can clone the source code (using `git clone https://github.com/nhaar/cp-music-wiki.git` or by downloading the code), and then, open the terminal in the directory you have downloaded the source code and run

`npm install`

Which will install all dependencies.

After this, go to PostgreSQL, create the user you will be using, and then create a database (any name) that you will use for the project.

After this, you should create a file named `config.js` in the root directory, and include the following content

```json
module.exports = {
  PORT: 5000,
  PG_USER: 'postgres',
  PG_PASSWORD: 'password',
  PG_PORT: 5432,
  PG_DATABASE: 'musicwiki',
  SALT : 'salt',
  SALT_ROUNDS: 10,
  ITERATIONS : 100,
  KEYLEN : 64,
  DIGEST : 'sha512',
  EMAIL: {
    service: 'Gmail',
    auth: {
      user: YOUR_EMAIL,
      pass: YOUR_EMAIL_PASSWORD
    }
  },
  URL: 'http://localhost:5000/'
}
```

Apart from the email, you can leave all information as that if you don't bother changing it. Just make sure the Postgres information is correct: you need to include the same database, user and user password as you set up in your postgres. The default port for postgres is 5432, so unless you changed it, you don't need to worry about it.

After this, you should be ready to go.

# Running in development

To run in development, you have two options:

1. `npm run start`

2. `npm run hot`

The difference is that the second option will refresh your page upon changes, though it is a bit unstable if you are changing pages a lot, so you should only use it for editting a single page many times.

# Running in production

To run in production, first build using `npm run build`. Then, you can start the server with `npm run production`