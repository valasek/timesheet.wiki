# Upgrade GO

1. List all new packages

`cd server`

`go list -m -u all`

2. Manually change new package versions in go.mod. Alternatively delete content of go.mod `required` section, run `go get -u all` and run `go mod tidy`

# Upgrade Vue
`cd client`

`npm upgrade -verbose`