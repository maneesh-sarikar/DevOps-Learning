# DevOps Troubleshooting: Examine Your Code with Static Analysis

**Date:** December 7, 2026  
**Status:** ✅ Completed  

## Overview
This lab demonstrates how to perform static code analysis on working Python and JavaScript source files using **Flake8** and **ESLint** to detect style violations, unused dependencies, and code quality issues without altering runtime behavior.

---

## Objectives & Commands

### Objective 1: Perform Static Analysis with a Python Linter
Analyzed `robot.py` with `Flake8`, excluded rule `E251` (unexpected spaces around keyword/parameter equals), and redirected output to a results file.

```bash
cd /home/pslearner/static-analysis/python
flake8 robot.py
flake8 --ignore=E251 robot.py
flake8 --ignore=E251 robot.py > flake_results.txt
cat flake_results.txt
```

### Objective 2: Correct Code to Satisfy the Python Linter
Verified Python parser error detection (`sdfsdfsdf`), removed the unused `robotRepository` import (`F401`) from `robot.py`, and confirmed execution and updated lint output.

```bash
python3 robot.py
flake8 --ignore=E251 robot.py > flake_results.txt
```

### Objective 3: Perform Static Analysis on JavaScript with ESLint
Analyzed `dataPacket.js` with `ESLint`, exported lint findings, and suppressed rule `new-cap` on a single constructor return statement using inline ESLint comments.

```bash
cd ~/static-analysis/javascript
npx eslint dataPacket.js
npx eslint dataPacket.js > eslint_results.txt
```

*Inline suppression added to `dataPacket.js`:*
```javascript
/* eslint-disable */
return new dataPacket(...);
/* eslint-enable */
```

```bash
npx eslint dataPacket.js > eslint_results.txt
```

### Objective 4: Correct Code to Satisfy the JavaScript Linter
Automatically resolved 96 of 97 remaining lint issues using ESLint's `--fix` flag and verified script execution with Node.js.

```bash
npx eslint dataPacket.js --fix
node dataPacket.js
npx eslint dataPacket.js > eslint_results.txt
```
	
