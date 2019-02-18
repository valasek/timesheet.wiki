# Steps to deploy on Heroku
``` bash
heroku login
heroku container:login
heroku container:rm web
heroku container:push web --app timesheet-cloud
heroku container:release web --app timesheet-cloud
```

# Other useful commands
``` bash
heroku run printenv
heroku ps -a timesheet-cloud
heroku logs --app timesheet-cloud
heroku config
```

# Useful links
* https://devcenter.heroku.com/articles/heroku-cli-commands
* https://devcenter.heroku.com/articles/container-registry-and-runtime

# Run cHeroku ontainer locally
`heroku container:run --app=timesheet-cloud timesheet -v`