## .gitignore
.gitignore is a configuration file in Git that tells Git which files and folders should NOT be tracked or pushed to GitHub.

## Where to create .gitignore?  
Create a file named .gitignore in your project's root directory.

## What should you put inside .gitignore?

```gitignore

# =========================
# ANGULAR / NODE.JS
# =========================

# Dependencies
node_modules/

# Angular cache
.angular/

# Build output
dist/
out-tsc/

# Logs
npm-debug.log*
yarn-debug.log*

# =========================
# .NET
# =========================

# Build output
bin/
obj/

# Visual Studio
.vs/
*.user
*.suo

# =========================
# ENVIRONMENT / SECRETS
# =========================

.env
.env.*
!.env.example

# =========================
# IDE
# =========================

.vscode/
.idea/

# =========================
# OS GENERATED FILES
# =========================

.DS_Store
Thumbs.db
desktop.ini

# =========================
# PYTHON (if applicable)
# =========================

__pycache__/
*.pyc
.venv/
venv/
```

## How to ignore one/all bin folder in gitignore
### **/bin/?
- * matches files/folders at one directory level.
- ** matches any directory depth.
- / at the end means a directory.