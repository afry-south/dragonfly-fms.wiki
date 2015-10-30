## Disclaimer and prerequisites 
This tutorial assumes that you use a Debian based Linux distribution in your computer. If you use something else you are free to amend the information of your solution to the different sections. Please update if some sections are updated or outdated, otherwise this wiki will contain disinformation and be contraproductive.

## Install eclipse

1. Make sure you have a version of Java installed on your computer that is compatible with eclipse 4.5 (Mars). Minimun java 7 JRE/JDK is required. Download java software [here](http://www.oracle.com/technetwork/indexes/downloads/index.html).
2. Download Eclipse 4.5 for [Linux 64bit](https://www.eclipse.org/downloads/download.php?file=/oomph/epp/mars/R1a/eclipse-inst-linux64.tar.gz) or [Linux 32bit] (  https://www.eclipse.org/downloads/download.php?file=/oomph/epp/mars/R1a/eclipse-inst-linux32.tar.gz)
and install in suitable area. If you are uncertain, use your home folder witch is the default option.

## Install git

The source code of the fms project is hosted [here](https://github.com/afconsult-south/dragonfly-fms).

Make sure you have git installed on on your computer. If you are new to git or are uncertain of the procedures look at this [page](https://www.howtoforge.com/tutorial/install-git-and-github-on-ubuntu-14.04/).

You must either use SSH or HTTPS to clone the fms git. Visit this [page](https://gist.github.com/grawity/4392747) if you don't know witch to use. SSH might be preferable for simplicity reason, but the choise is yours.

The clone command for SSH is:

`git clone git@github.com:afconsult-south/dragonfly-fms.git`

The clone command for HTTPS is:

`git clone https://github.com/afconsult-south/dragonfly-fms.git`
