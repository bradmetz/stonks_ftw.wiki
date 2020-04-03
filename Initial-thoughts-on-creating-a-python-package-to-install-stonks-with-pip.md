So as I was playing with my remote instance of elasticsearch, I wanted to try and download my stonks code to the server and run it.  The first thing I ran into was missing dependcies (pandas, etc).  This lead me down a bit of a rabbit hole on creating python packages.  Now I have to say the Pypi/pip setup is pretty slick.  I started quickly working through the following tutorial:  [https://packaging.python.org/tutorials/packaging-projects/](https://packaging.python.org/tutorials/packaging-projects/)

This quickly let me into some reading on python virtualenv : [https://packaging.python.org/tutorials/installing-packages/#creating-and-using-virtual-environments](https://packaging.python.org/tutorials/installing-packages/#creating-and-using-virtual-environments)

All of this seems like a better way to distribute a finished product (if I ever decide to get there).  For now this is something I am going to leave as I want to keep my focus on data analytics first.  But I may revisit this if I come up with something that I think might be useful.  

For now, I am just going to install the packages I need on the server manually.  Oh, and for good measure, here is a quick check to make sure you are not in a virutalenv once you are done:

```
import sys
hasattr(sys, 'real_prefix')
```

Should return false if you are outside virtualenv.  Only virtualenv environments have a real_prefix attribute.[*](https://stackoverflow.com/questions/1871549/determine-if-python-is-running-inside-virtualenv)
