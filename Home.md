Welcome to the vasishth.github.io wiki!

# Delete .DS_Store files in github

    find . -name .DS_Store -print0 | xargs -0 git rm -f --ignore-unmatch
    echo .DS_Store >> .gitignore
    git add .gitignore
    git commit -m '.DS_Store banished!'
    git push

# Julia usage

Create symlink: https://julialang.org/downloads/platform/

    sudo mkdir -p /usr/local/bin
    sudo rm -f /usr/local/bin/julia
    sudo ln -s /Applications/Julia-1.8.app/Contents/Resources/julia/bin/julia /usr/local/bin/julia