Change the terminal's size:
open setting (cmd+,), search: 
```
terminal.integrated.scrollback=1000000
```

May need to change the shell's profile to adjust the environment variables too. 
For zsh, 
```
vi .zshrc
export HISTSIZE=1000000
export SAVEHIST=1000000
```