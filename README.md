# introduction-to-renv-exercises

This repo is the companion to the [Introduction to renv](https://lmu-osc.github.io/introduction-to-renv/) tutorial. It contains exercises to help you practice using renv.

## TL;DR: Get Started

> **Want to jump straight in?**
>
> 1. Get the exercise files: [fork and clone this repository](#forking-this-repo)
> 2. Open the folder for the exercise you want to do. If it has an `.Rproj` file, open that in RStudio before starting.
> 3. Read and follow the `README.md` in that exercise folder.
>
> The exercises are independent, so you can work through any of them. For background, see the [Introduction to renv tutorial](https://lmu-osc.github.io/introduction-to-renv/).

## Forking this Repo

To complete the exercises in this repository, we recommend forking this repo and then cloning the fork to your personal computer.

If you have already completed the [Introduction to version Control with git and GitHub within RStudio](https://lmu-osc.github.io/Introduction-RStudio-Git-GitHub/) tutorial, your computer should already be set up to complete everything needed for forking.

If you have not completed that tutorial _or_ you have not independently set-up git and GitHub, then you can skip to the Zip File section below.

### Forking

GitHub provides thorough, but also relatively brief, [instructions on how to fork a repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo#forking-a-repository) and beginning using it. For this exercise, you only need to concern yourself with the [Forking a repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo#forking-a-repository) and [Cloning your forked repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo#cloning-your-forked-repository) sub-sections.

### Zip File

If you run into problems with forking _or_ cloning, then you can download this repo as a `.zip` file by pressing the green "Code" drop down button above and selecting the "Download ZIP" button.

The downside to this is that you won't be able to `git pull` changes in the future, and, more importantly, you will not be able to push your progress to GitHub or open Pull Requests for instructors to review. (That said, review by an instructor is in no way required.)

## Instructions

The instructions for each exercise are in the README file in the corresponding exercise folder.

If you wish to have an instructor review your work, please first fork this repository to your own GitHub account. Then, complete the exercises and push your changes to your forked repository. Finally, submit a pull request to the original repository.

# R Versions and the Restore Exercise

The restore exercise workflow updates the lockfile on `main` each month using the current R release. A lockfile records a specific R and package environment, so this does not guarantee that the same snapshot will restore under every R release. Check `restore-exercises/renv.lock` for the R version it was generated with.
