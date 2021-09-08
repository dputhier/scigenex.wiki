# Implement a new function

A step-by-step to implement a new function in the package.

Before started, be sure that develop branch is up-to-date with the remote repository branch.  
```
git checkout develop
git pull
```

1. Create a new feature branch from the develop branch
```
git checkout develop
git checkout -b feature_new_function
```
2. Create the function in R folder

3. Add specially formatted roxygen comments (@title, @description, @param, @return, @export, @examples,...)

4. If necessary, add newly imported package in DESCRIPTION file and load them with library in the load section.

5. If necessary, add newly used function from imported package in import_packages.R

6. Generate and update the documentation (in man files) with roxygen2::roxygenise()
   Be sure that your current directory is in the package directory.

