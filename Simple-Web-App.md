
I want to create a simple web app (using modern language) that deploys to a cloud environment with minimal overhead to get started. It will also need to store data in a structured database. 

To summarise
1. Modern Language
1. Minimal deploy into cloud environment
1. Store data in structured database

## Modern Language

Options:
1. Ruby
1. Swift
1. Javascript

I went with Javascript as it enables use on server side, web browsers, iOS (react native) and android (react native). Ruby was web server side and UI. Swift was mainly iOS althought there are some nice early moves with things like [vapor](https://github.com/vapor/vapor)

I will also be following the [builderbook](https://builderbook.org) to leverage nextjs (a page paged framework for react js) and re-learn some modern techniques with javascript and the web.

## Minimal deploy into cloud environment

Options:
1. Heroku
1. Now

I have chosen now at this point as it require nothing to get started. Heroku still requires a refresher on how its slugs and things work. 

## Store data in structure database

Given the choice of javascript I found a object relational mapper (ORM) called [Sequelize](http://docs.sequelizejs.com) that looks ready to ease the mapping of javascript object back to relational structure. 

It also supports `'mysql'|'sqlite'|'postgres'|'mssql'` which is the selection I am interested in. 

Initially for testing I want to use sqlite to avoid two cloud providers.

For working with the data and schema I want to use a modern UI on mac so I opted for [tableplus](https://tableplus.io). Its free for simple use (offers an upgrade for enterprise) and supports the good relational databases. 

