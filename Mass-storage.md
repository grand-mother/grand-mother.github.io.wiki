## Clients
Mass data storage is done at CC-IN2P3 on HPSS. Data access is provided
by [iRODS](https://irods.org/). You'll need an iRODS client in order to
upload or download data. There are several options at your disposal:

1. Install `irods-icommands` following these
   [instructions](https://irods.org/download/). Note that it requires admin
   rights. The `icommands` package adds shell like commands prefixed with an
   `i`, e.g. `ils`, `iget`, etc ... Check the
   [documentation](https://docs.irods.org/master/icommands/user/) for a list
   of all available commands.
   > At CC-IN2P3, `irods-icommands` is already installed on the interactive
   > machines (cca.in2p3.fr).

2. Alternatively, e.g. if you don't have admin rights, you can use
   [ishell][ishell]. It allows to navigate iRODS data with shell like commands,
   by emulating an (ssh/ftp) connection. It can also be used in command line
   mode, or as a Python module.

   _Installation_, can be done from [PyPi](https://pypi.org/project/irods-shell)
   e.g. using pip:
   ```bash
   pip install --user irods-shell
   ```
   Alternatively, you can also clone the source and run `python setup.py install
   --user`. Note that you'll need
   [python-irodsclient](https://github.com/irods/python-irodsclient) to be
   installed first. On Linux you might need to add `.local/bin` to your `PATH`
   env variable, if not already done.

   >  On **fh1** ishell is _already installed_ in
   > `/project/fh1-project-huepra/le6232/soft/ishell`. Though you'll need to
   > source the `setup.sh` file or add this step to your .bashrc.

   Once properly configured you can navigate the iRODS data by issuing the
   `ishell` command. Alternatively you can also execute [ishell][ishell]
   scripts, see for example [put-events.ish](share/irods/put-events.ish), or run
   ishell in interpreted mode with the `-c` option, e.g.
   `ishell -c "cd grand; ls"`.

   [ishell]: https://github.com/niess/ishell

3. Finally, in Python, you can use the
   [irods-pythonclient](https://github.com/irods/python-irodsclient). It is a
   pure Python implementation, hence it can be installed without admin rights.
   Note that [ishell][ishell] is built on top of this module. Therefore, the
   Python Client API can be called as well from [ishell][ishell].

## Initialization

1. Create an `~/irods` folder and copy
   [irods_environment.json](share/irods/irods_environment.json) inside it. This
   file specifies the server settings.

2. Run `iinit`, provided by `irods-icommands` or [ishell][ishell]. Note that
   you need to know our iRODS password.

__Note__ that this procedure needs to be done __only once__ for a given
host/login nodes.

## Data sets

| Description | Location |
|:-:|:-:|
| Preliminary flat array simulation (__old data format__) | `~/grand/sim/flat-100x100km2` |
| Hot spot cross-check | `~/grand/sim/hotspot-150x67` |
