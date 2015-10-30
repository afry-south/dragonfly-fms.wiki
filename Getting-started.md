## Disclaimer and prerequisites 
This tutorial assumes that you use a Debian based Linux distribution in your computer. If you use something else you are free to amend the information of your solution to the different sections. Please update if some sections are updated or outdated, otherwise this wiki will contain disinformation and be contraproductive.

## Install and configure git

The source code of the fms project is hosted [here](https://github.com/afconsult-south/dragonfly-fms).

Make sure you have git installed on on your computer. If you are new to git or are uncertain of the procedures look at this [page](https://www.howtoforge.com/tutorial/install-git-and-github-on-ubuntu-14.04/).

You must either use SSH or HTTPS to clone the fms git. Visit this [page](https://gist.github.com/grawity/4392747) if you don't know witch to use. SSH might be preferable for simplicity reason, but the choise is yours.

The clone command for SSH is:

`git clone git@github.com:afconsult-south/dragonfly-fms.git`

The clone command for HTTPS is:

`git clone https://github.com/afconsult-south/dragonfly-fms.git`

## Install eclipse

1. Make sure you have a version of Java installed on your computer that is compatible with eclipse 4.5 (Mars). Minimun java 7 JRE/JDK is required. Download java software [here](http://www.oracle.com/technetwork/indexes/downloads/index.html).
2. Download Eclipse 4.5 for [Linux 64bit](https://www.eclipse.org/downloads/download.php?file=/oomph/epp/mars/R1a/eclipse-inst-linux64.tar.gz) or [Linux 32bit] (  https://www.eclipse.org/downloads/download.php?file=/oomph/epp/mars/R1a/eclipse-inst-linux32.tar.gz)
and install in suitable area. If you are uncertain, use your home folder witch is the default option.

### EGit Eclipse plug-in for Git
1. In Eclipse, go to _Help->Install new software..._.
2. Enter _http://download.eclipse.org/egit/updates_ in the _Work with_ field and press enter.
3. Install the _Eclipse Git Team Provider_ plug-in
4. Make sure the project is connected to the version control system by right-clicking the project in Eclipse and going to _Team->Share project_. If the project is already shared, all version control operations should already be visible, but if not, share the project.

If your repository has already been cloned to the hard drive, go to `File->Import->Git->Projects from Git->Next->Existing local repository` and select the folder where the `.git` folder of your cloned repository resides.

### Eclipse workspace
#### Workspace configuration
Before using your Eclipse workspace, some recommended settings for it are provided here. The settings are accessed in Eclipse by going to _Window->Preferences_. Most of the suggested settings listed in this section can also be set as project-specific settings. If you do not wish to set these settings for the entire workspace, wait until you have the project in place and edit these settings for the project only then.

#### Set auto-save when build and text encoding
In the _Preferences_ menu, go to _General->Workspace_

* Enable automatic save when building: Check the _Save automatically before build_ box
* Select text encoding to UTF-8: Look under _Text file encoding_ and select _Other: UTF-8_
* Set line delimeter type to Unix: Look under _New text file line delimiter_ and select _Other: Unix_

#### Editor Settings
In the _Preferences_ menu, go to _General->Editors->Text Editors_.

* Set tab width to 2
* Uses spaces instead of tabs: Check the _Insert spaces for tabs_ box
* Enable line numbering: Check the _Show line numbering_ box
* Enable print margin: Check the _Show print margin_ box and set the margin to 80

#### Set code style formatter
In the _Preferences_ menu, go to _C/C++ General->Formatter_. Since we are using a GNU compiler, it seems appropriate to set _Active profile_ to _K&R_.

#### Build console settings
In the _Preferences_ menu, go to _C/C++->Build->Console_.

* Check the _Always clear console before building_, _Open console when building_, _Bring console to top when building_ and _Wrap lines on the console_ boxes.
* Increase _Limit console output_ to 5000 lines.

#### Enable launching of previously launched application
In the _Preferences_ menu, go to _Run/Debug_. Under _Launch operation_, set _Always launch previously launched application_. This makes Eclipse use the previously launched debug configuration by default.
