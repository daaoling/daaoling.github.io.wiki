tags: Node.js 

[TOC]

# Install Node.js 

## On Mac

in mac os, you could use [nvm](https://github.com/creationix/nvm#install-script) manage different node.js version

### install nvm 

nvm is node.js version manager

To **install** or **update** nvm, you can use the install script using cURL:

```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.1/install.sh | bash
```

or Wget:

```
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.1/install.sh | bash
```
**notice that install.sh could use lastet version in github**

The script clones the nvm repository to ~/.nvm and adds the source line to your profile (~/.bash_profile, ~/.zshrc, ~/.profile, or ~/.bashrc).

```
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh" # This loads nvm
```
### install node.js env

```
nvm install stable
nvm install v6.9.5

nvm list #show local install versions

nvm use 6.9.5 #just modify current tab bash $PATH , if you open other tab bash node version is default version

nvm current ## set current node use version
node -v

nvm --help #learn from help or readme.md
```

### start hello world 

first, use npm install module (npm like python pip)

```
mkdir -p ~/Development/lesson1
npm init #to create package.json
npm install module_name --save #add module_name to package.json
```

## On Windows

use [nvm-windows](https://github.com/coreybutler/nvm-windows) manage node.js version

offical [install reference](https://github.com/coreybutler/nvm-windows/wiki) 

1.download [noinstall](https://github.com/coreybutler/nvm-windows/releases) version

2.extract to C:\nvm-noinstall, execute intsall.cmd to set some variable

![1](./png/1.png)
![2](./png/2.png)
<!--![image_1bef2a6l71i3pj6dh9t10qmj3e9.png-46.7kB][1]-->
<!--![image_1bef3eu0sj7b134pl771ivfm3rm.png-2.8kB][2]-->

3.set PATH 

    "%PATH%;%NVM_HOME%;%NVM_SYMLINK%"

4.cp -f C:\settings.txt C:\nvm-noinstall\settings.txt

5.config

<!--![image_1bef4gsp11fp5h82pri1cfop841t.png-8.5kB][3]-->
![3](./png/3.png)

6.test

    nvm -verion //test if nvm install 
    nvm install v6.9.5 //install v6.9.5 in NVM_HOME
    nvm use 6.9.5 //NVM_SYMLINK to v6.9.5 install PATH


# CenterOS 7

https://github.com/cnpm/nvm

git clone https://github.com/cnpm/nvm.git ~/.nvm && cd ~/.nvm && git checkout `git describe --abbrev=0 --tags`

add this line to ~/.bash_profile and source it
    . ~/.nvm/nvm.sh 

use mirror 
append to .bash_profile, and `source .bash_profile`, also you can using .bashrc file as well

  NVM_NODEJS_ORG_MIRROR=http://npm.taobao.org/mirrors/node