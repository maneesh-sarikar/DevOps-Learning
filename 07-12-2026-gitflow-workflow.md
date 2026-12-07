# Implementing a GitFlow Workflow

**Date:** December 7, 2026  
**Status:** ✅ Completed  

## Overview
This lab demonstrates structured Git branching using `git-flow-next` and commit topology visualization with `git-graph` across `main`, `develop`, `feature/*`, `release/*`, and `hotfix/*` branches.

---

## Objectives & Commands

### Objective 1: Verify the Lab Environment
Confirmed lab initialization (`SYSTEM COMPLETE`), verified the preconfigured `lab` Git repository status, and checked `git-flow-next` and `git-graph` versions.

```bash
ls
cd lab
git status
git flow version
git graph --version
```

### Objective 2: Configure the Repository for GitFlow
Created the `develop` branch alongside `main`, initialized GitFlow with standard branch prefixes (`feature/`, `bugfix/`, `release/`, `hotfix/`, `support/`), and verified the configuration.

```bash
cd lab
git branch
git branch develop
git branch
git flow init
git flow overview
```

### Objective 3: Create a Feature
Created `feature/new-nav-item` from `develop`, added `Camping Destinations` to `index.html`, committed the change, and merged the feature back into `develop`.

```bash
git flow feature start new-nav-item
git status
code .
git status
git commit -a -m 'New nav item'
git status
git branch
git graph
git flow feature finish new-nav-item
git branch
git graph
```

### Objective 4: Manage a Release
Started `release/1.0.0`, created an urgent production `hotfix/fix-nav-name` (`Equipment` → `Gear` in `index.html`), finished the hotfix into `main` and `develop`, updated `release/1.0.0` with the hotfix, and finished the release with tag `1.0.0`.

```bash
git flow release start 1.0.0
git graph

git flow hotfix start fix-nav-name
code .
git commit -a -m 'Switching equipment to gear'
git graph
git flow finish
git graph

git checkout release/1.0.0
git flow update
git graph

git status
git flow finish
git graph
```
