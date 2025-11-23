# hlehle
Invoice system 
# create project folder and add README
mkdir Owethu
cd Owethu
cat > README.md <<'EOF'
# Owethu
MTN invoice
EOF

# initialize git, commit, and set main
git init
git add README.md
git commit -m "Initial commit: add README"
git branch -M main

# add HTTPS remote (replace if different)
git remote add origin https://github.com/hlengiwesylvia04-art/Owethu.git

# push main
git push -u origin main

# create branch without spaces and push
git checkout -b MTN-invoice
git push -u origin MTN-invoice
