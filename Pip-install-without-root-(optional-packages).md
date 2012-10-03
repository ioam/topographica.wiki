## The problem

The *gitinstall.py* script should be able to fetch Topographica's major dependencies for you, even without root access. Behind the scenes, it achieves this by creating a virtualenv for you and calling ```pip install``` appropriately.

The problems lie with non-essential packages you wish to install but which fail to install with using pip due to missing system libraries. Normally, you could easily satisfy these dependencies using your package manager but without root access this won't be possible.

## Activating the virtualenv

If you haven't got root access, chances are you used *gitinstall.py* and have a topo virtualenv. First you need to activate it. On Posix:

```bash
source external/topo/bin/activate
```

On Windows:

```
\path\to\env\Scripts\activate
```

Use ```workon topo``` if you are using [virtualenvwrapper](http://virtualenvwrapper.readthedocs.org/en/latest/install.html). Now you can run ```pip install <package>``` which should work in **most** cases.

## Building missing libraries

If ```pip install X``` fails due to libraries lacking on your system, you will need to build them yourself. For this example, we assume you are trying to install [PyTables](http://www.pytables.org/) but the HDF5 libraries are not available. Once you've unpacked the source code of hdf5:

```
cd hdf5-1.8.9
./configure --enable-cxx --prefix=<Build PATH>
make install
```

Now activate your topo virtual environment, prepend the paths to the appropriate environment variables (Posix systems):

```
export CPATH="<PATH TO INCLUDE (.h files)>:$CPATH"
export LD_RUN_PATH="<PATH TO LIB (.so files)>:$LD_RUN_PATH"
export LIBRARY_PATH="<PATH TO LIB (.so files)>:$LIBRARY_PATH"
```

You run python and now  ```import tables``` should work. Make sure you add this export command to your .bashrc (for example) if you want the change to persist between sessions.


<!-- Comments for sqlite3 support (IPython history)
# For sqlite3 itself [http://www.sqlite.org/download.html]
#./configure --prefix=<Build PATH>

# This builds _sqlite3 into Python
# ./configure --prefix=<PATH to Python-2.6.4> --includedir=<PATH to sqlite header>

# Then lib-dynload needs to be on the PYTHONPATH so that  _sqlite3.so can be found.

# eg: PYTHONPATH="<PATH to Python-2.6.4/lib/python2.6/lib-dynload:$PYTHONPATH" python
 -->