## Disclaimer and prerequisites 
This tutorial assumes that you use a Debian based Linux distribution in your computer. If you use something else you are free to amend the information of your solution to the different sections. Please update if some sections are updated or outdated, otherwise this wiki will contain disinformation and be contraproductive.

## Install eclipse

1. Make sure you have a version of Java installed on your computer that is compatible with eclipse 4.5 (Mars). Minimun java 7 JRE/JDK is required. Download java software [here](http://www.oracle.com/technetwork/indexes/downloads/index.html).
2. Download Eclipse 4.5 for [Linux 64bit](https://www.eclipse.org/downloads/download.php?file=/oomph/epp/mars/R1a/eclipse-inst-linux64.tar.gz) or [Linux 32bit] (  https://www.eclipse.org/downloads/download.php?file=/oomph/epp/mars/R1a/eclipse-inst-linux32.tar.gz)
and install in suitable area. If you are uncertain, use your home folder witch is the default option.

## Install and configure git

The source code of the fms project is hosted [here](https://github.com/afconsult-south/dragonfly-fms).

Make sure you have git installed on on your computer. If you are new to git or are uncertain of the procedures look at this [page](https://www.howtoforge.com/tutorial/install-git-and-github-on-ubuntu-14.04/).

You must either use SSH or HTTPS to clone the fms git. Visit this [page](https://gist.github.com/grawity/4392747) if you don't know witch to use. SSH might be preferable for simplicity reason, but the choise is yours.

The clone command for SSH is:

`git clone git@github.com:afconsult-south/dragonfly-fms.git`

The clone command for HTTPS is:

`git clone https://github.com/afconsult-south/dragonfly-fms.git`
### EGit Eclipse plug-in for Git

In Eclipse, go to Help->Install new software....
Enter http://download.eclipse.org/egit/updates in the Work with field and press enter.
Install the Eclipse Git Team Provider plug-in
Make sure the project is connected to the version control system by right-clicking the project in Eclipse and going to Team->Share project. If the project is already shared, all version control operations should already be visible, but if not, share the project.
If your repository has already been cloned to the hard drive, go to File->Import->Git->Projects from Git->Next->Existing local repository and select the folder where the .git folder of your cloned repository resides.