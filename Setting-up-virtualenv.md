In environments where you don't have root access virtualenv and virtualenvwrapper can be extremely useful to satisfy dependencies and easily switch between different environments.

## Installation

Add the following lines to your ~/.bashrc, where VENVPATH should be replaced with the full path to where you intend to keep everything associated with the virtual environments and all references to Python should be replaced with the version you'll be using.

```bash
# User specific aliases and functions
export VENVPATH=$HOME/opt
export PATH=$PATH:$VENVPATH/Python/bin
export PYTHONPATH=$VENVPATH/Python/lib/python2.6/site-packages
source /VENVPATH/Python/bin/virtualenvwrapper.sh
export WORKON_HOME=$VENVPATH/.virtualenvs
```

Then execute the following, again replacing all references to Python 2.6 with the system version:

```bash
$ export VENVPATH=$HOME/opt
$ source ~/.bashrc >& /dev/null && mkdir -p $VENVPATH/Python/lib/python2.6/site-packages
$ easy_install --prefix=$VENVPATH/Python pip
$ pip install virtualenvwrapper --install-option="--prefix=$VENVPATH/Python/" && source ~/.bashrc

$ mkvirtualenv --python=python2.6 --no-site-packages topo
```
Or with your custom Python build:

```bash
module unload python && mkvirtualenv --no-site-packages --python=..../bin/python topo
```

## Associated Links:

Overview of [living with virtualenv and using GitHub](http://thelinuxexperiment.com/guinea-pigs/jon-f/python-development-on-linux-and-why-you-should-too/)

Making life even better: [Virtualenvwrapper](http://www.doughellmann.com/projects/virtualenvwrapper/)

Installing [virtualenvwrapper without root access](http://blogs.nopcode.org/brainstorm/2011/06/23/how-to-install-python-modules-with-virtualenv-on-uppmax/).

[Virtualenv hooks](http://mathematism.com/2009/07/30/presentation-pip-and-virtualenv/), allow you to add hooks when activating or deactivating an environment (e.g. switch to the topographica directory).