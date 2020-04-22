# Before installing abICS

Please make sure that Cython and one of the MPI implementation (e.g., Open MPI) are installed before installing abICS.

``` bash
$ pip3 install cython

# in the case of using homebrew on macOS, for example
$ brew install open-mpi
```

# Install registered abICS

The following command

``` bash
$ pip3 install abics
```

installs abICS library and command `abics`.

If you want to install abICS locally because, for example, you have no permission to write files,
the following command

``` bash
$ pip3 install --user abics
```

installs files into your home directory, `~/.local`.

# Install from local source files
## download
### With Git (recommended)

``` bash
$ git clone https://github.com/issp-center-dev/abics
```

### Without Git
``` bash
$ wget https://github.com/issp-center-dev/abics/archive/master.zip
$ unzip master.zip
```

## With `pip`

### Make a wheel file by

``` bash
$ ./make_wheel.sh
```

### install

``` bash
$ pip3 install --user dist/abics-*.whl
```

### update

``` bash
$ pip3 install --user --no-deps --force-reinstall dist/abics-*.whl 
```

## Without `pip`

``` bash
$ export PYTHONPATH=$Path_To_abics:$PYTHONPATH
```