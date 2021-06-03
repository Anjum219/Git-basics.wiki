Create a new repository on GitHub. To avoid errors, do not initialize 
the new repository with README, license, or gitignore files. You can add 
these files after your project has been pushed to GitHub.

open git bash and write the following commands

`git init`

```git remote add origin https://github.com/<user_name>/<repository_name>.git```

Repository is linked. Now to push the contents every time, use following commands.

git add .

git commit -m "commit message"

git push origin master