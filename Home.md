This is how I started this project.
1. I used create-react-app to create the project fantasyrl. That created and populated a folder on my hard drive called fantasyrl.
2. I ran the application in development environment
$ npm start
3. Once npm was running successfully, I exited REPL by pressing CTRL/C.
4. I logged into GitHub and created an empty repository (no license or .gitignore) which I also called fantasyrl.
5. I create a new git repository in the fantasyrl folder on my hard drive
$ git init
6. I added all changed file paths to staged changes
$ git add .
7. I committed all staged changes
$ git commit -m "initial commit"
8. I added a remote repository
$ git remote add origin https://github.com/gurjotmakkar/website.git
9. I pushed the local repository to remote repository on GitHub
$ git push origin master
REMEMBER THAT IF YOU WANT TO DEPLOY TO A LIVE ENVIRONMENT YOU NEED TO CREATE A NEW BRANCH TO DEPLY TO AND USE NPM BUILD.