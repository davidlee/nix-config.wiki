[This article!
](https://www.atlassian.com/git/tutorials/dotfiles) explains how I manage my dotfiles. 

I strive to keep things simple by keeping dotfiles outside Nix where possible, to avoid a longer feedback cycle and rewriting boilerplate.

I maintain a separate private bare repo which also overlays $HOME for non-public data. 