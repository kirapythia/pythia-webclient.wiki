Follow [Github flow](https://guides.github.com/introduction/flow/).

1. Create and checkout new feature branch. Please, follow name conventions when naming your branches (`<your initials/<descriptive branch name>`). 

    Terminal: `git checkout -b <branch name>` 

    VS Code: Click checkout button (displays title "checkout" on mouse hover) from the bottom left corner and select "+ create new branch"

1. Before commit add changes to staging

    Terminal: `git add <files>`

    VS Code: Open Git-tab from the left pane and click +-icon either from changes header to add all changes or next to each file to add changes to individual files 

1. Commit changes. Write descriptive commit messages and use imperative mood.
    
    Terminal: `git commit -m <commit message>`
    VS Code: Add a commit message to the Message text box and click ✓-button above the text box
1. Push changes to remote repository

   Terminal: `git push <remote name> <branch name>`

   VS Code: Click the sync button from the bottom bar (the second from the left, displays title "Synchronize Changes" on mouse hover) and select correct remote

1. Go to [https://github.com/kirapythia/pythia-webclient](https://github.com/kirapythia/pythia-webclient) and open a pull request (instructions found [here](https://help.github.com/articles/creating-a-pull-request/)).  

1. After the pull request is approved and merged change current branch back to master

    Terminal: `git checkout master`

    VS Code: Click the checkout button and select "master" from the list of branches.

1. Pull changes from the remote to the local repository

    Terminal: `git pull <remote name> <branch name>`

    VS Code: Click sync button (the same button used to push changes to the remote)

1. GOTO 1
