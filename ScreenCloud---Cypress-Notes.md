# Cypress dependencies

- GitHub Desktop
- Node
- VSCode
- NPM account with access to the Repo
- ZSH as default shell (oh-my-zsh)

[Can add notes here how to get setup]

##  Steps to get an app setup for Cypress testing

- Open GitHub Desktop
- Open the repo in Visual Studio Code - Repository > Open in Visual Studio Code
- cd to the app and run the following commands:

1. npm install

Steps 2-4 can now be skipped if you have yarn setup

2. cd e2e
3. npm install
4. cd ..
5. npm run start (this should open your browser to localhost:3000)

Open a new terminal window and cd to e2e then run

6. npm run cy:open 


## Notes: 

There is a tsconfig.json file in the e2e directory, the following line needs updated in the

**From:**
"types": ["cypress", "node", "../cypress-testing-library/typings"]

**To:**
"types": ["cypress", "node", "@testing-library/cypress"]


APP.TS - is the tests that are written






