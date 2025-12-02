# General

We want TEKSI modules to be technically as similar and simple as possible to avoid extra maintenance and high development costs. This Guide is meant to explain as clearly as possible how you can use git / GitHub to contribute to TEKSI modules (code and documentation)

## Git process
We rely on similar git based development process as QGIS, see [here](https://docs.qgis.org/latest/en/docs/developers_guide/git.html#) for more informations about how to contribute using git.

## Prerequisites 
⚡As we rely on git/GitHub, you will need a GitHub account to contribute.

😥 Feeling lost? Check the following terminology to better understand how Git based development works :
* Git : versioning language to help people develop on a single code base
* GitHub : The platform you are actually on
* Repository : 🗃️ One repository for each module is hosted under the TEKSI organisation
* Fork : 🤝 A copy of the code you create to help you contributing
* Branch : 🌲 A copy of the code where you store only modifications you want to bring
* Commit : 😊 To save your changes, going step by step, commit by commit so you don't break everything at once
* Pull Request : 😎 Once your satisfied or you want to exchange with the community about some work you want to bring.
* Code Review : 🕵️ A simple check to perform that what you propose will not make everything explode!
* Merge :🎄 Success, every will soon enjoy your modifications!
* Release : 🎁 100% Ready, every user can taste how nice your contribution is!
* Pre-Release : Not 100% Ready, but you can test it easily

## Getting started

Having already a GitHub account? Then go to next step! 🥳 Otherwise go here to create one : 

Create a fork of your favorite TEKSI Module :

![How_to_fork](https://github.com/user-attachments/assets/4c6bc718-f02c-45a4-8b9f-ecccbcda09cc)

Create a branch to provide your corrections and enhancements to the code / documentation

![How_to_branch](https://github.com/user-attachments/assets/963bb6cb-2ecd-4c50-9288-54804243093b)

Choose your favorite tool either :

### A. Web based Github editor (Press `.` to access it)

![How_to_web_editior](https://github.com/user-attachments/assets/d1c02a13-3582-4fe2-8cba-ab8ad940247c)

See [GitHub Web editor Tips and tricks](https://github.com/teksi/Home/wiki/GitHub-Web-editor-tips-and-tricks) to know more about it or refer to the [official documentation](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor#about-the-githubdev-editor) and the [VS Code documentation](https://code.visualstudio.com/docs/getstarted/getting-started)

### B. Desktop GitHub editor

Clone Repository locally
Switch to your branch
Start editing

### C. Old school commandline

```
git clone ...
git checkout `my_branch_name`
```

... edit and then...

```
git add .
git commit -m "Done this, done that"
git push origin `my_branch_name`
```

Add your contributions / corrections

Create a Pull Request

🥳YAY!🥳 Now you will be able to contribute to anything around TEKSI Modules.
Just don't forget, your job is not finished :

Next steps :
1. Make sure everything runs smoothly after your changes
2. Ask someone to review what you did
3. Be friendly and discuss with others to make your proposed changes effective for the TEKSI community.
4. Join us, if not already done.
