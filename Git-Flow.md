Este repo está destinado a enseñar los comandos básicos de git-flow.
## Git-Flow
![](https://wac-cdn.atlassian.com/dam/jcr:cc0b526e-adb7-4d45-874e-9bcea9898b4a/04%20Hotfix%20branches.svg?cdnVersion=1217)

## Git
Comandos git para copiar y sincronizar un repo remoto hacia local.
Se requiere instalar [gitflow](https://github.com/nvie/gitflow).
```bash
git clone https://github.com/helttonrl/exercism.git
git checkout develop
git pull origin develop
git branch -a
git flow init 
git flow feature start "name"
git flow feature finish "name"
git flow feature publish "name"
git flow hotfix start "name"
git flow release start "name"
```
Más comandos de gitflow
```bash
git flow feature [list] [-v]
git flow feature start [-F] <name> [<base>]
git flow feature finish [-rFk] <name|nameprefix>
git flow feature publish <name>
git flow feature track <name>
git flow feature diff [<name|nameprefix>]
git flow feature rebase [-i] [<name|nameprefix>]
git flow feature checkout [<name|nameprefix>]
git flow feature pull <remote> [<name>]
```
