### Quick Start (Get all necessary files and create default assignment)

Copy the following shell script to a file, `setup.sh`, give necessary permissions via `chmod +x setup.sh` then run with `setup.sh`. This file, when run, will create the necessary directory structure, clone the necessary repos and create a sample assignment that will be available for students to upload to (TODO).

```bash
# Setup a basic project (DEVELOPMENT ONLY)

read -p "Developer? " dev

read -p "Remove previous directories? " yn
if [ $yn = "y" ]; then
	rm -fr csci1200
	rm -fr site
fi

echo "Creating new directory structure"

# Setup csci1200 "data and code" directory
mkdir csci1200
mkdir csci1200/bin
mkdir csci1200/code
mkdir csci1200/code/hwconfig
if [ dev = "y" ]; then
	git clone -b develop-Grader git@github.com:JFrei86/HWserver.git csci1200/code/rcos
else
	git clone -b develop-Grader https://git@github.com/JFrei86/HWserver.git csci1200/code/rcos
fi

# Create default class.json
mkdir csci1200/results
cp csci1200/code/rcos/Sample_Files/sample_data/class.json csci1200/results/class.json

# Setup Site
if [ $dev = "y" ]; then
	echo "Creating site..."
	git clone -b develop-site git@github.com:JFrei86/HWserver.git site
else
	echo "Creating site..."
	git clone -b develop-site https://git@github.com/JFrei86/HWserver.git site
fi

echo "Creating sample assignment"
cp -r csci1200/code/rcos/Sample_Files/sampleConfig/HW1 csci1200/code/hwconfig/HW1

if [ $dev = "y" ]; then
	read -p "Add symlink to /var/www? (for apache)" yn
	if [ $yn = "y" ]; then
		sudo rm "/var/www/hws"
		sudo ln -s "$(pwd)/site/public" "/var/www/hws"
	fi
	echo "You can now access the site at 127.0.0.1/hws"
fi
```
In order to set up the server to run, clone the site branch into the top level of your directory structure.  Then, for each class, clone the Grader Branch into a folder called "RCOS" under the "code" folder.  Also in this "code" folder should be a folder called "HWCONFIG" which in turn holds folders for each assignment with the config files.  (See the directory structure file under sample files)