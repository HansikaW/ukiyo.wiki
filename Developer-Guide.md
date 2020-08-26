We'd love it if you can help us develop Ukiyo and we are glad you thought of reading this developer guide before contributing!

Before working on a pull request please let us know by creating or commenting on an issue on [GitHub](https://github.com/leopardslab/ukiyo/issues).

## How can you help us?
* You can report any issues you found on [GitHub](https://github.com/leopardslab/ukiyo/issues)
* Help us improve our [Documentation](https://github.com/leopardslab/ukiyo/wiki)
* Write a blog post on ukiyo- push based container update tool
* Send us PR on Ukiyo 
* Contribute Code to ukiyo! Issues labeled `good first issue`, `help wanted` and `bug` are good to start with

## Pull Requests
* Before creating a PR, always make sure there is a relevant issue for it. If not, create one yourself.
* Run locally before raising PR, this checks for standard Go code styles.

## Dev Setup Guide
* Install Go. Version 1.13.5+ and Docker.
* To install project dependencies, Setup docker
```sh
$ go mod init ukiyo
$ go mod tidy
```
* Create docker binary file
```sh	
$ set GOARCH=amd64
$ set GOOS=linux
$ go build -ldflags="-s -w" -o ukiyo main.go
```
* The ukiyo-agent is available at https://hub.docker.com/r/agentukiyo/ukiyo
