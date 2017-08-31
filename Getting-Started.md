# Development Environment

## Install VS Code
1. Visit https://code.visualstudio.com/download
2. Download appropriate version of VS Code
3. Install by clicking .deb file or use `sudo dpkg -i <package-name>`
4. Search from application launcher and click



### Install VS Code Extensions
1. On left pane click extensions icon at the bottom or press shift-ctrl-x
2. Search EditorConfig for VS Code and click install
3. Search ESLint and click install
4. Search Jest and click install

## Install Node.js and npm Packages
1. If Curl is not installed, install Curl `sudo apt-get curl`
2. Instal Node.js and npm `curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs`


 ## Install Git
1. sudo apt-get install git
2. Configure your GitHub user information `git config --global user.email "my.email@example.com"` and  
`git config --global user.name "My Name"`  
3. Create and add a ssh key using instruction in:
https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/  


# Setup Project
1. Create a local folder for project `mkdir <myproject>` `cd <myproject>` 
1. Clone Git repository `git clone git@github.com:kirapythia/pythia-webclient.git`
1. `cd pythia-webclient ` and install project dependencies `npm install`
1. Open VS Code and click File>Open Folder... select \<myproject\>/pythia-webclient

