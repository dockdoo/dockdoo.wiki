PRE:
1.- Create a new github repository to new client, we must have a domain and a cleaned Server access.
2.- Clone the scaffolding docker in the new repo, and feel free to customize it (min. prod and test domains in .env)
3.- We must create a env variable CLIENT with the repository name:
edit .bashrc (nano /root/.bashrc) and add export CLIENT="[reponame]"

Go!
1.- Clone this repo in your local machine
2.- You must set dockdoo-install variables (version, gituser, gitpwd, produrl, testurl)
3.- execute the script:`ssh root@remoteServer "bash -s" < ./dockdoo-install`


