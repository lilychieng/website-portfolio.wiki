# Project Setup
## Windows
### Install GitHub CLI
This will save some hassle in the future so you don't have to copy your Personal Access Token (PAT) from GitHub each time you want to push to your repo.
* Open command prompt and type ``winget upgrade --id GitHub.cli``.
* Open bash and type ``winpty gh auth login``.
### Install Node.js Package Manager (NPM) 
* Open command prompt and type ``winget install -e --id OpenJS.NodeJS``.
* Open bash in the project directory and type ``npm install graphql graphql-request html-react-parser moment react-multi-carousel sass`` to install all the packages for the project.


