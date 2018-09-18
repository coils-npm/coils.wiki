### Install
```
$ npm install coils -g
```
### New Application Named `Hello`
```
$ coils new Hello -d mysql
$ cd hello
$ npm i
$ node start.js
```

## Abount DB 
- config db in `config/database.json`
- create db
```
$ coils db:create [--env production]
```
- drop db
```
$ coils db:drop [--env production]
```

### generate
```
coils generate model User username:string,email:string
coils generate controller api/v1/Users [index|show|update|delete]
coils generate seed User
```

### destroy
```
coils destroy controller api/v1/Users
```

### migrate
```
coils db:migrate
```

### rollback
```
coils db:rollback
coils db:rollback:all
```

### seed
```
coils generate seed User
coils db:seed
coils db:seed:undo
coils db:seed:undo:all 
```
