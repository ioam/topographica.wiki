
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
./configure --enable-cxx --prefix=<Build PATH>/exports/work/inf_ndtc/s0787336/tools/BUILD/h5lib/
make install
```

Now activate your topo virtual environment, prepend the path to the library files to the LD_LIBRARY_PATH
(Posix system) and export it like so:

```
export LD_LIBRARY_PATH="<Path to lib folder holding HDF5 libraries>:$LD_LIBRARY_PATH"
```

You run python and now  ```import tables``` should work. Make sure you add this export command to your .bashrc (for example) if you want the change to persist between sessions.

