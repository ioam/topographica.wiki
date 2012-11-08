In some environments the https protocol may not be available. In order to use submodules without changing the .gitmodules file you can do one of the following:

1. Run `git config --global url."git@github.com:".insteadOf https://github.com/`
2. Modify your .gitconfig (in your home folder) to contain the following lines:

         [url "git@github.com:"]
           insteadOf = https://github.com/

In order to use SSH with GitHub you will also have to set up SSH Keys as detailed in [these instructions](https://help.github.com/articles/generating-ssh-keys).