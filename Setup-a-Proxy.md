# Setup a Proxy

You want to set up a MANUAL proxy for both HTTP and HTTPS. Your `URL` and `Port` should be
provided by the TetherFi app on the Hotspot status screen when it is running.

## Windows
![Proxy Manual Configuration](https://github.com/pyamsoft/tetherfi/assets/7267458/0d0bf0f6-64af-4593-b497-43ffbd3be98b)


## MacOS

### GUI

You should set the Proxy settings in the Network -> Details panel.

![Proxy Manual Configuration](https://github.com/pyamsoft/tetherfi/assets/7267458/bdf2cb5d-5dbb-4a49-a9e5-0cf274aca233)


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

A CLI program may not respect these global options though and may provide its own method for
configuring proxy connections.


## Linux

### GUI

Depending on your desktop environment, your options may visually appear different.
Configuration though is the same.

![Proxy Manual Configuration](https://github.com/pyamsoft/tetherfi/assets/7267458/bb15da31-db98-45f3-8f2d-6a0db01ce352)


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

A CLI program may not respect these global options though and may provide its own method for
configuring proxy connections.

## Android

You first need to connect to the Wi-Fi network, and then in to Manage
Network and edit the Proxy Settings to Manual.
<img src="https://github.com/pyamsoft/tetherfi/assets/7267458/106ec6df-399a-4e5b-9bba-3f255bf6353c" width="400" alt="Android Proxy Settings" />
