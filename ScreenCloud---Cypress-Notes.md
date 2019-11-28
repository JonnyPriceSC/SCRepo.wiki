# Cypress dependencies

- GitHub Desktop
- Node
- VSCode
- NPM account with access to the Repo

[Can add notes here how to get setup]

# Steps to get an app setup for Cypress testing

- Open GitHub Desktop
- Open the repo in Visual Studio Code - Repository > Open in Visual Studio Code
- cd to the app and run the following commands:

 - npm install
 - npm run start
 - cd to e2e run npm install
 - cd ..
 - npm run start
 - npm run cy:open 


# Notes: there is a tsconfig.json file in the e2e directory
The following line needs updated in the

**From:**
"types": ["cypress", "node", "../cypress-testing-library/typings"]

**To:**
"types": ["cypress", "node", "@testing-library/cypress"]


APP.TS - is the tests that are written






