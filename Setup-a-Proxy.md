# Setup a Proxy

## Linux

### GUI

### CLI
On the command line, some programs will respect the environment option `http_proxy` and `https_proxy`.
You must configure your shell as follows.
```bash
$ export http_proxy="http://${TETHERFI_HOST}:${TETHERFI_PORT}"
$ export https_proxy="https://${TETHERFI_HOST}:${TETHERFI_PORT}"
$ export HTTP_PROXY="http://${TETHERFI_HOST}:${TETHERFI_PORT}"
$ export HTTPS_PROXY="https://${TETHERFI_HOST}:${TETHERFI_PORT}"  
```

So for a setup with a proxy URL of `192.168.49.1` and a port of `8228` your exact command is
```bash
$ export http_proxy="http://192.168.49.1:8228"
$ export https_proxy="https://192.168.49.1:8228"
$ export HTTP_PROXY="http://192.168.49.1:8228"
$ export HTTPS_PROXY="https://192.168.49.1:8228"
```