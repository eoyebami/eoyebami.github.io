## Global RC

* Below is the global RC file I use in all linux based systemss

```console
alias gc="git commit"
alias gch="git checkout"
alias gs="git status"
alias ga="git add"
alias gp="git push origin"
alias gb="git branch"
alias gsw="git switch"
alias gfr="git fetch && git rebase"
alias gbd="git branch -D"
alias gtd="git tag -d"
alias k='kubectl'
alias kctx='kubectx'
alias kns='kubens'
alias gfr='git fetch && git rebase'
alias gan='gc --amend --no-edit'
alias ols='open "$(ls -tr $HOME/Desktop/*.png | tail -1)"'
alias ip='curl checkip.amazonaws.com | pbcopy'

function kmeta(){
  k get pods $1 -o jsonpath="{.metadata.$2}" | jq
}

function kpspec(){
  k get pods $1 -o jsonpath="{.spec.containers[*].$2}"
}

function kspec(){
  k get pods $1 -o jsonpath="{.spec.containers[*].$2}" | jq
}
```
