This manual was created for Ubuntu 10.04 before I found http://help.github.com/linux-set-up-git/

1. Install Git in Ubuntu:
```
sudo apt-get install git-core
```
2. Install Grafic User Interface (GUI) for git:
```
sudo apt-get install git-gui
```
Run GUI by command "git gui", If you do not like ugly font apply following:
```
sudo aptitude install tk8.5
sudo update-alternatives --config wish
```
and pick /usr/bin/wish8.5 from the list (3)

3. Just another GUI for git management
``` 
sudo apt-get install giggle 
```

----


### Install Maven3

1. Download binaries http://maven.apache.org/download.html

2. Unpack them and copy to /usr/shared/maven3

3. add to ~/.bashrc

```
export M2_HOME=/usr/share/maven3
export M2=$M2_HOME/bin
export PATH=$M2:$PATH
```

===============================================================================
Install CVS
```
sudo apt-get install cvs
```
