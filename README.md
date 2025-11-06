git init
echo "# mi_dark_repo" >> README.md
echo "node_modules/" > .gitignore
git add .
git commit -m "Primer commit"
git remote add origin https://github.com/yojhanlucanatoscano-sudo/mi_dark_repo.git
git branch -M main
git push -u origin main
