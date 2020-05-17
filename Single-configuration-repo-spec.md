* All dokun services are defined in a repo called dokun.git, i.e. dokun@server:dokun.git
* The dokun.git repo is created upon the initial installation of dokun.
* dokun.git includes TOML files which describe these per app:
    * environment
    * ports
    * domains
    * volumes
    * networking
* One could have multiple TOML files per app, or one.
* A central conf repo per server (instead of separate repo per app) means that you could also
    * have server-specific information there
    * and deploy same repo into production, staging, etc
* TOML instead of YAML because it's simpler
* docker-compose is too level as we need config for domains, etc
* Kubernetes YAMLs too complicated
* When one git pushes it will apply the changes and redeploy what is needs to.
* The way to apply chages is to compare docker inspect output with the git repo, or check the filesystem for which git repos exist.
* When user calls dokun create, commit a new configuration file, which includes
    * app configuration
    * with commented out sections so that one doesn't have to remember the dokun format
    * one could also just edit the dokun.git repo directly
* Secrets
    * [git-secret.io](https://git-secret.io/)
    * investigate if we could use the same dokun ssh key as encryption key

## Configuration TOML

```
type = "service"
name = "prod-api"
ports = "3000"
domains = [
  "myapp.com",
  "www.myapp.com"
]

[env]
DATABASE_URL = "postgres://postgres:123@aws:prod-db"
SECRET_KEY = "sq1$%1j%(%=kjn%n$%w8#d^svjgqopl+$$do@)fzb%0ae@y^^s"

[volumes]
"/home/dokun/assets-in-host" = "/assets-in-container"
```