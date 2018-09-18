# Use [shipit-deploy](https://github.com/shipitjs/shipit)
```
$ npm install --save-dev shipit-cli
$ npm install --save-dev shipit-deploy
```

1. Create a `shipitfile.js` at the root of your project

```
module.exports = shipit => {
	// Load shipit-deploy tasks
	require('shipit-deploy')(shipit)
	
	shipit.initConfig({
		default: {
			deployTo: '/mnt/www/app-name',
			repositoryUrl: 'https://github.com/user/super-project.git',
			keepReleases: 8,
		},
		staging: {
			servers: 'deploy@staging.super-project.com',
			branch: 'develop',
		},
		production: {
			servers: [{
				host: 'app1.myproject.com',
				user: 'john',
			}, {
				host: 'app2.myproject.com',
				user: 'rob',
			}],
			branch: 'master'
		}
	})
	// shipit staging pm2:start
	shipit.task('pm2:start', function() {
		console.log('======= - pm2 start - =======')
		console.log('--- before status ---')
		shipit.remote('pm2 list', {cwd: `${shipit.config.deployTo}/current`});
		console.log('--- run start or restart task ---')
		shipit.remote('pm2 startOrGracefulReload pm2.config.json', {cwd: `${shipit.config.deployTo}/current`});
		console.log('--- end status ---')
		setTimeout(() => {
			shipit.remote('pm2 list', {cwd: `${shipit.config.deployTo}/current`});
		}, 5000)
	})
}
```
create `pm2.config.json`
```
{
  "name": "app-name",
  "script": "start.js",
  "cwd"   : "/mnt/www/app-name/current",
  "log_date_format": "YYYY-MM-DD HH:mm Z",
  "instances": 2,
  "merge_logs": true,
  "exec_mode": "cluster",
  "kill_timeout" : 5000,
  "ignore_watch": ["node_modules", "logs", "public"],
  "watch_options": {
    "followSymlinks": false
  },
  "error_file" : "./logs/pm2-err.log",
  "out_file"   : "./logs/pm2-out.log",
  "env": {
    "NODE_ENV": "production"
  },
  "args": [
    "--color"
  ]
}
```

部署
```
$ [npx] shipit staging deploy
$ [npx] shipit staging pm2:start
```