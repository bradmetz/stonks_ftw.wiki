# Unhandled dependencies outside my dev environment

Right now I am using Anaconda/Spyder for my python development.  This means that many of the common libraries used for data analysis are already installed and available.  As an experiment, I tried to just run my initialization.py script on my server which is running a barebones python 3.7 interpreter (no IDE, no other bells and whistles).  

Here are some of the issues I ran into along with solutions that worked for me:

Missing pandas:  I chose to install pandas via pip.  This meant that I needed to install pip.  I tried to do this via running the get-pip.py script from pypi [link](https://pip.pypa.io/en/stable/installing/)

Error:  Missing package dist_utils.  Alright so to resolve this I ran the following:

`sudo apt-get install python3-distutils --reinstall`[*](https://stackoverflow.com/questions/23626034/importerror-no-module-named-distutils)

Then tried to run the get-pip.py script again. SUCCESS!

Now try and install pandas again using:

```python3 -m pip install pandas```

Seemed to work.  Tried running my initialize.py script again ... but alas, another missing package (lxml).  Now thats kind of weird given the pandas install should have caught this.  I may submit an issue to the pandas team later to identify this but in the meantime, lets install lxml.

```python3 -m pip install lxml```

Ok now lets try (hopefully) one last time to run initialize.py.... and it successfully runs.  
  
## Getting lazygit running

First issue run into is missing add-apt package on server.  So install using:
https://itsfoss.com/add-apt-repository-command-not-found/

`sudo apt-get install software-properties-common
sudo apt-get update`

Now back to installing lazygit from install instructions on git readme.  



