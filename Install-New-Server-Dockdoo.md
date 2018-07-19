# Scaffolding configuration
1. Create a new github repository `[reponame]` for the new client, we must have a domain and a cleaned Server access.
    - The repository must be **private** :warning:
2. Clone the scaffolding docker in your local machine
    - `git clone https://github.com/dockdoo/aldabase.git [reponame]`
3. Rename the name of the remote repository to upstream 
    - `git remote rename origin upstream`
4. Add the repository created for the client as origin
    - `git remote add origin https://github.com/dockdoo/[reponame].git`
5. Feel free to customize the docker (min. `DOMAIN_TEST` and `DOMAIN_PROD` domains in .env)
6. Do not forget add the modified files and commit the changes to the repository!
7. Push the repository into the client `[reponame]`
    - `git push -u origin 10.0`

# Server configuration
~~1. We must create an environment variable `CLIENT` with the repository name:~~
1. The environment variable is now created with the script dockdoo-install! :clap: 

# Go!
1. If you have not already done so, clone the dockdoo repo in your local machine
    - `git clone https://github.com/dockdoo/dockdoo.git`
2. ~~You must set `dockdoo-install` variables to access the private repository of the client~~
    ~~- `version, gituser, gitpwd`~~
    ~~- Alternatively you can use a token, that is, `https://<token>@github.com/` ... but be warned that the script is prepared for gituser/gitpwd by default.~~
2. The variables are now set as arguments in the dockdoo-install script
3. Execute the script: ~~`ssh root@remoteServer "bash -s" < ./dockdoo-install`~~
    - `ssh root@remoteServer "bash -s" -- < ./dockdoo-install "-t token -v version -o organization -c client"` (Note the `--` before the redirection `<`.
4. Praise the Lord of dockdoo to work properly :pray:


