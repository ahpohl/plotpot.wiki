### Install package from AUR

Download and install package
```
yaourt -S python-plotpot
```

### Upgrade AUR package if new version available

1. Download the AUR pkgbuild
```
git clone https://aur.archlinux.org/python-plotpot.git
```
2. Edit the version number
3. Commit the changes
```
makepkg --printsrcinfo > .SRCINFO
git add PKGBUILD .SRCINFO
git commit -m "upload new version to aur"
git push
```
Tip: If you forgot to commit the .SRCINFO, use the following to fix the git repo
```
git filter-branch --tree-filter 'makepkg --printsrcinfo > .SRCINFO' HEAD
```
4. Build and install the new package
```
yaourt -S python-plotpot
```

