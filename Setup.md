# Setup Project on Windows
## Clone Repository
Installing GitHub CLI will save some hassle in the future so you don't have to copy your Personal Access Token (PAT) from GitHub each time you want to push to your repo.
* In command prompt type ``winget upgrade --id GitHub.cli``.
* In bash type ``winpty gh auth login``.
* In bash, go to the directory you want to store the project and type ``git clone https://github.com/lilychieng/website-portfolio.git``.
## Download Dependencies
We'll need Node.js Package Manager (NPM) to install all the packages we need.
* In command prompt type ``winget install -e --id OpenJS.NodeJS``.
* In bash and in the project directory type ``npm install graphql graphql-request html-react-parser moment react-multi-carousel sass``.
* You'll also need [Tailwind CSS](https://tailwindcss.com/docs/installation). In bash type ``npm install -D tailwindcss``.


