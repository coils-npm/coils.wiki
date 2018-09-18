# Controller base [Koa-Router](https://github.com/alexmingoia/koa-router)

Command
```
$ coils generate controller api/v1/Users [index|show|update|delete]
```
this command will generate files:
- `app/controllers/api/v1/UsersController`

the controller default create code like below
`coils generate controller api/v1/Orders index`
```
let BaseController = require('./BaseController')
class OrdersController extends BaseController {
    constructor () {
        super({prefix: 'api/v1/orders'})
        // index
        this.get('/', async (ctx, next) => {
          ctx.body = []
        })
    }
}
module.exports = OrdersController
```
Controller auto inherit same folder `BaseController`. Maybe you should change or create it.