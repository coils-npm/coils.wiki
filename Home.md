### Install
```
$ npm install coils -g
```
### New Application, eg: Named `Hello`, use `Mysql`
```
$ coils new Hello -d mysql
$ cd hello
$ npm i
```
db default use `sqlite`, more db support look [here](http://docs.sequelizejs.com/manual/installation/getting-started)

create db (`sqlite skip it`)
```
$ coils db:create [--env production]
```

migrate (create table)
```
coils db:migrate
```

### Run Project
```
$ node start.js
```

### Go to Console
```
$ coils console
```