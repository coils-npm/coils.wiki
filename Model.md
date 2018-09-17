```
$ coils generate model User username:string
```
```
$ coils generate model Shop name:string,desc:text
// or
$ coils generate model Shop name:string desc:text
```
this command will generate below files
> `db/migrations/xxxxxxxxxx-create-shop.js`
- `Shops` table migration define
> `app/models/Shop.js`
- `Shop` model used op db. eg: `let shops = await Shop.all()`
- `Shop` is a global var.
> `app/models/defines/shop.js`
- this file define shop fields[`Schema`] & relation [`hasMany`, `belongsTo`] with other model

### `db/migrations/xxxxxxxxxx-create-shop.js`
```
'use strict';
module.exports = {
  up: (queryInterface, Sequelize) => {
    return queryInterface.createTable('Shops', {
      id: {
        allowNull: false,
        autoIncrement: true,
        primaryKey: true,
        type: Sequelize.INTEGER
      },
      name: {
        type: Sequelize.STRING
      },
      desc: {
        type: Sequelize.TEXT
      },
      created_at: {
        allowNull: false,
        type: Sequelize.DATE
      },
      updated_at: {
        allowNull: false,
        type: Sequelize.DATE
      }
    });
  },
  down: (queryInterface, Sequelize) => {
    return queryInterface.dropTable('Shops');
  }
};
```
if you set `encode` or `index`, you can change the file, eg:
```
return queryInterface.createTable('Shops', {
      ...,
      user_id: {
        type: Sequelize.INTEGER,
        references: {
          model: 'User',
          key: 'id'
        },
        // allowNull: false
      },
      updated_at: {
        allowNull: false,
        type: Sequelize.DATE
      }
    }, {
	    charset: 'utf8mb4',
	    collate: 'utf8mb4_general_ci'
    }).then(() => queryInterface.addIndex('Shops', ['name'], {
		    indicesType: 'UNIQUE'
		    // indexName: 'composite_index'
	    }
    ));
```
more info, please check [sequelize migration](http://docs.sequelizejs.com/manual/tutorial/migrations.html)
### `app/models/Shop.js`
```
let ApplicationRecord = require('./ApplicationRecord')
class Shop extends ApplicationRecord {
	constructor () {
		super(...arguments)
	}
}
module.exports = Shop
```
### `app/models/defines/shop.js`
```
'use strict';
module.exports = (sequelize, DataTypes) => {
  const Shop = sequelize.define('Shop', {
    name: DataTypes.STRING,
    desc: DataTypes.TEXT
  }, {
    underscored: true,
  });
  Shop.associate = function(models) {
    // associations can be defined here
  };
  return Shop;
};
```
if you want define [associations](http://docs.sequelizejs.com/manual/tutorial/associations.html), eg:
```
Shop.associate = function(models) {
  // associations can be defined here
  this.belongsTo(models.User)
};
```
if you do like top, you can use like this
```
let shop = await Shop.find(1)
let user = await shop.getUser()
```

