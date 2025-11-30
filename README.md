# New-Project Step-by-Step Manual

_This repository contains the initial setup for the *New-Project*, including main and development branches._

_Below is the step-by-step guide on how to create a new repository, initialize it, work with branches, and merge changes._

---

## 1. Create a new directory
mkdir new-project

## 2. Navigate to the directory
cd ./new-project

## 3. Initialize a new Git repository
git init

## 4. Create a README.md file
echo "# New-Project Step-by-Step Manual" > README.md

## 5. Add file to the staging area
git add README.md

## 6. Commit the changes
git commit -m "init"

## 7. Create and switch to a new branch named development
git switch -c development

_* Don't use -c argument if branch already created_
