# Upgrade GO

1. List all new packages

`cd server`

`go list -m -u all`
or
`go get -u github.com/psampaz/go-mod-outdated`
`go list -u -m -json all | go-mod-outdated -update`

2. Manually change new package versions in go.mod. Alternatively, delete the content of go.mod `required` section, run `go get -u all` and run `go mod tidy`

# Upgrade Quasar
`cd client`

`quasar upgrade`
will list all packages which can be upgraded

`quasar upgrade -i`
will do the upgrade

# Upgrade Vue
`cd client`

`npm upgrade -verbose`