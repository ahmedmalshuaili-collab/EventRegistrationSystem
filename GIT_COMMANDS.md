# Git command guide

Run these commands in the project folder. Use your own GitHub account and real group details.

```bash
git init
git add main.py README.md
git commit -m "Create project structure and README"

git add main.py
git commit -m "Add participant registration feature"

git add main.py
git commit -m "Add participant list and view feature"

git add main.py
git commit -m "Add participant search feature"

git add main.py
git commit -m "Add update and delete features"

git add main.py
git commit -m "Add registration summary and data structures"

git checkout -b feature-readme-update
git add README.md
git commit -m "Improve project documentation"

git checkout main
git merge feature-readme-update
git log --oneline --graph --all
```

Then create a new repository on GitHub and follow GitHub's instructions to connect and push this folder. Do not claim the push or screenshots are complete until you have done them. Use screenshots from your own GitHub repository.
Project files are tracked using Git, and changes are saved through commits.