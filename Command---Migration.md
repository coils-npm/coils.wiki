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

### Generate
```
coils generate model User username:string,email:string
coils generate controller api/v1/Users [index|show|update|delete]
coils generate seed User
```

### Destroy
```
coils destroy controller api/v1/Users
```

### Migrate
```
coils db:migrate
```

### Rollback
```
coils db:rollback
coils db:rollback:all
```

### Seed
```
coils generate seed User
coils db:seed
coils db:seed:undo
coils db:seed:undo:all 
```
