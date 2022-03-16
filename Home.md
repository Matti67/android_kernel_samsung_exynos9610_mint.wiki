Welcome to the android_kernel_samsung_exynos9610_mint wiki!  
#### For this wiki we assume that my remote repository is called origin and upstream repository it's called TenSeventy7

This is a step by step guide to build los19.0 and kernel Mint-Beta too  
1.  fork repository https://github.com/FreshROMs/android_kernel_samsung_exynos9610_mint.git  
2.  git remote add TenSeventy7  https://github.com/FreshROMs/android_kernel_samsung_exynos9610_mint.git  
3.  git fetch TenSeventy --all --tags  
4.  To push new repository to origin : For that, you need to make a local branch based on any upstream branch you want to push to origin:  
+ git branch abranch upstream/abranch  
+ git checkout abranch
+ git merge upstream/master
5.  git push -u origin abranch  
6.  git log --graph --all --decorate --oneline --source  
7.  gitk --all