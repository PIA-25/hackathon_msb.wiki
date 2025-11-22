---

# 🚀 **TEAM GIT WORKFLOW CHEAT SHEET**

This document explains:

* your personal working branch(es)
* where to create PRs
* exact commands to checkout, update, commit, push
* **how to create a PR from your sub-branch into the main branch**
* how PR reviewing works
* how PR merging works
* universal rules

---

# 🛑 **GLOBAL RULES (EVERYONE MUST FOLLOW)**

### ❌ Never push directly to shared branches:

```
backend
frontend
game
ai
develop
main
```

### ✔ Always work inside **your personal branch**, for example:

```
backend-<user-name>
frontend-<user-name>
```

### ✔ Always create PRs into the correct main branch:

| If you work on… | PR goes into… |
| --------------- | ------------- |
| Backend         | `backend`     |
| Frontend        | `frontend`    |
| Game            | `game`        |
| AI              | `ai`          |

---

# ⭐ **HOW TO CREATE A PULL REQUEST FROM YOUR PERSONAL BRANCH**

This is the most important part — follow these steps *exactly*.

---

## 🔹 1. Make sure you are on *your* branch

Example:

```bash
git checkout backend-<user-name>
git pull
```

---

## 🔹 2. Stage, commit, and push your changes

```bash
git add .
git commit -m "your message"
git push
```

If it’s the first push ever:

```bash
git push -u origin <your-branch-name>
```

---

## 🔹 3. Go to GitHub

Navigate to the repository.

GitHub will show a yellow banner:

> **Compare & Pull Request**

Click it.

---

## 🔹 4. Make sure the PR settings are correct

### It MUST show this pattern:

```
FROM (compare):   your-branch-name
TO (base):        the main area branch
```

Examples:

### Backend worker:

```
FROM: backend-<user-name>
TO:   backend
```

### Frontend worker:

```
FROM: frontend-<user-name>
TO:   frontend
```

### Game worker:

```
FROM: game-<user-name>
TO:   game
```

### AI worker:

```
FROM: ai-<user-name>
TO:   ai
```

---

## 🔹 5. Click **Create Pull Request**

Add a description and you're done! 🎉

---

# ⭐ **HOW TO KEEP YOUR PERSONAL BRANCH UP TO DATE**

Before starting new work:

### Backend:

```bash
git checkout backend-<user-name>
git pull origin backend
```

### Frontend:

```bash
git checkout frontend-<user-name>
git pull origin frontend
```

### Game:

```bash
git checkout game-<user-name>
git pull origin game
```

### AI:

```bash
git checkout ai-<user-name>
git pull origin ai
```

---

# 👀 **HOW TO REVIEW A PR**

1. Open the PR
2. Review the code
3. Leave comments or approve

---

# 🔧 **HOW TO MERGE A PR (maintainers only)**

1. Open the PR
2. Click **Merge pull request**
3. **DO NOT** delete personal branches — they are reused

---

---

# 👤 **INDIVIDUAL CHEAT SHEETS (PERSONAL BRANCH + PR TARGET + COMMANDS)**

Below is the section for each team member, exactly detailing their workflow.

---

# ## **candiarodri96**

### **Personal Branch:**

```
backend-candiarodri96
```

### **PR Target:**

```
backend
```

### **Workflow:**

```bash
git checkout backend-candiarodri96
git pull
git pull origin backend
git add .
git commit -m "message"
git push
```

---

# ## **Fredrikrudden**

### **Personal Branches:**

```
frontend-Fredrikrudden
game-Fredrikrudden
```

### **PR Targets:**

```
frontend
game
```

### **Frontend Workflow:**

```bash
git checkout frontend-Fredrikrudden
git pull
git pull origin frontend
git add .
git commit -m "message"
git push
```

### **Game Workflow:**

```bash
git checkout game-Fredrikrudden
git pull
git pull origin game
git add .
git commit -m "message"
git push
```

---

# ## **Nasaonsteroids**

### **Personal Branches:**

```
backend-Nasaonsteroids
frontend-Nasaonsteroids
```

### **PR Targets:**

```
backend
frontend
```

### **Backend Workflow:**

```bash
git checkout backend-Nasaonsteroids
git pull
git pull origin backend
git add .
git commit -m "message"
git push
```

### **Frontend Workflow:**

```bash
git checkout frontend-Nasaonsteroids
git pull
git pull origin frontend
git add .
git commit -m "message"
git push
```

---

# ## **philipthorell**

### **Personal Branches:**

```
backend-philipthorell
frontend-philipthorell
ai-philipthorell
```

### **PR Targets:**

```
backend
frontend
ai
```

### **Backend Workflow:**

```bash
git checkout backend-philipthorell
git pull
git pull origin backend
git add .
git commit -m "message"
git push
```

### **Frontend Workflow:**

```bash
git checkout frontend-philipthorell
git pull
git pull origin frontend
git add .
git commit -m "message"
git push
```

### **AI Workflow:**

```bash
git checkout ai-philipthorell
git pull
git pull origin ai
git add .
git commit -m "message"
git push
```

---

# ## **pythonp1rate**

### **Personal Branch:**

```
game-pythonp1rate
```

### **PR Target:**

```
game
```

### **Workflow:**

```bash
git checkout game-pythonp1rate
git pull
git pull origin game
git add .
git commit -m "message"
git push
```

---

# ## **Saioda42**

### **Personal Branch:**

```
backend-Saioda42
```

### **PR Target:**

```
backend
```

### **Workflow:**

```bash
git checkout backend-Saioda42
git pull
git pull origin backend
git add .
git commit -m "message"
git push
```

---

# ## **Turillin**

### **Personal Branches:**

```
backend-Turillin
game-Turillin
```

### **PR Targets:**

```
backend
game
```

### **Backend Workflow:**

```bash
git checkout backend-Turillin
git pull
git pull origin backend
git add .
git commit -m "message"
git push
```

### **Game Workflow:**

```bash
git checkout game-Turillin
git pull
git pull origin game
git add .
git commit -m "message"
git push
```

---

# ## **theebsm**

### **Personal Branch:**

```
ai-theebsm
```

### **PR Target:**

```
ai
```

### **Workflow:**

```bash
git checkout ai-theebsm
git pull
git pull origin ai
git add .
git commit -m "message"
git push
```

---

# ## **renukadevi1204**

### **Personal Branch:**

```
ai-renukadevi1204
```

### **PR Target:**

```
ai
```

### **Workflow:**

```bash
git checkout ai-renukadevi1204
git pull
git pull origin ai
git add .
git commit -m "message"
git push
```

---

# ## **yoeltew**

### **Personal Branch:**

```
ai-yoeltew
```

### **PR Target:**

```
ai
```

### **Workflow:**

```bash
git checkout ai-yoeltew
git pull
git pull origin ai
git add .
git commit -m "message"
git push
```

---

# ## **WIlliamss05**

### **Personal Branch:**

```
game-WIlliamss05
```

### **PR Target:**

```
game
```

### **Workflow:**

```bash
git checkout game-WIlliamss05
git pull
git pull origin game
git add .
git commit -m "message"
git push
```

---
