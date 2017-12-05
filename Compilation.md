# Compilation steps using Maven

Follow current steps to compile **Droidefense**

To successfully compilate latest version of Droidefense, please follow next guidelines:

1. Clone remote repository
```
git clone git@github.com:droidefense/engine.git
```
or if you have ssh banned on your network, use HTTPS instead as follows:
```
git clone https://github.com/droidefense/engine
git clone git@github.com:droidefense/engine.git
```
2. Execute `build.sh` script
```
cd engine
./build.sh
```

## Building script

In case you are wondering what the hellis the script doing, please check it out:

```bash
#!/bin/bash

function prerequirements(){
	echo " ########################################## "
	echo ' Installing prerequisites...'
	echo " ########################################## "

	sudo apt install -y maven
}

function main(){

	echo " ########################################## "
	echo ' Building droidefense from current version'
	echo " ########################################## "

	mvn clean install

	echo " Building done "
}

set -e
prerequirements
main
```
