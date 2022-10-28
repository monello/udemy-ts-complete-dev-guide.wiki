# Setup

## Go onto github.com and create a repo “udemy-ts-complete-dev-guide”
1. Add a nice description. This will automatically be added to your README (if you add it now, before hitting create repo)
1. If it’s a course code-along, then note the course name, link to the course and the author
1. Add some tags to the repo, what languages and concepts etc.  
1. Create a README
1. Pick a license. I just generally pick the MIT 
1. Hit the Create button

## Before you clone
1. Check that you are happy with your repo description
1. Check that you are happy with your README file
1. Start a Wiki for the repo
    1. This can be done after cloning as it doesn't get cloned with, but while you are in prep-mode just get the basic in place for now
    1. Home Page - created automatically when you create the first page, even if you rename that page
    1. 01 Course Prep page
        * copy the contents of this page and adapt the course name where applicable
    1. 02 Course Notes - copy the intro and table structure from this repo as a start
    1. Useful Resources

## Clone the repo locally
![image](https://user-images.githubusercontent.com/187608/197317650-349e5c97-d4c4-44a8-a2c2-ad3290a19f8f.png)

1. Open a Git Bash terminal in the folder where you want to clone the project

![image](https://user-images.githubusercontent.com/187608/197317878-c64cf74e-0158-481f-a50e-d8e6bc5db586.png)

2. Don't create any folders just run: 

```
git clone git@github.com:monello/udemy-ts-complete-dev-guide.git
```

3. Set your GitHub username and password in the gitconfig for this project (mine is different than my work details, that is why I set it per each personal project)

```
cd udemy-ts-complete-dev-guide
git config user.name "monello"
git config user.email "louw.morne@gmail.com"
```

4. Double-check the username and email

```
git config --get user.name
git config --get user.email
```

5. Open the project in VS Code

```
code .
```