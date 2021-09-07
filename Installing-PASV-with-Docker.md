The easiest way to get started with PASV is by using the [Docker image](https://hub.docker.com/r/mooreryan/pasv) we have created.

As long as you have [Docker installed](https://docs.docker.com/get-docker/) and running on your system (and [Perl](https://www.perl.org), but if you've got Docker running, then you've probably got Perl), you can use the [pasv_docker](https://github.com/mooreryan/pasv/blob/master/bin/pasv_docker) Perl script located in the [bin](https://github.com/mooreryan/pasv/tree/master/bin) directory of this repository instead of the Ruby program.

## Getting the `pasv_docker` script

This set of commands will download the PASV Docker wrapper script to `~/bin` and set it to executable:

```bash
$ \curl "https://raw.githubusercontent.com/mooreryan/pasv/master/bin/pasv_docker" > ~/bin/pasv_docker
$ chmod 755 ~/bin/pasv_docker
```

If you don't have `curl` try `wget` or downloading manually using a web browser.

Now, as long as Docker is up and running, you can use the `pasv_docker` script as you would the standard `pasv` program.

```bash
$ pasv_docker --version
  # Pipeline version: 1.3.0
  # Lib version: 0.5.0
  # Copyright 2017 - 2020 Ryan Moore
  # Contact: moorer@udel.edu
  # Website: https://github.com/mooreryan/pasv
  # License: MIT
```

Note that if it is the first time you've used the wrapper script, you will see some more output about downloading the Docker image, but that should only happen once unless you delete the downloaded image.
