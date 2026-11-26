alias gs='git status'
alias gl='git log'
alias ga='git add'
alias gd='git diff'
alias gb='git branch'
alias gba='git branch -a'
alias gc='git checkout'
alias gdt='git diff-tree --no-commit-id --name-only -r' # Show files in a commit (gdt <commit-hash>).
alias gdt1='git diff-tree --no-commit-id --name-only -r $(git log --pretty=format:'%h' -n 1)' # Show last commit files.