You may want to test your generated code after the OneLang compiler compiles it to various target languages. To make this possible you need a backend server which has the appropriate compilers and/or runtime environment installed and served via [server.py](https://github.com/koczkatamas/onelang/blob/master/server.py).

## How to setup the compiler backend

Currently the compiler backend is tested on `Ubuntu 16.04` via WSL (Windows Subsystem for Linux) and `macOS 10.13`. It may work natively on Windows if every compiler is installed natively, but this was never tested.

On `Ubuntu 16.04` the following packages has to be installed: `python`, `ruby`, `php`, `perl`, `default-jdk` (or any other JDK), `maven`, `mono-mcs`, `golang-go`, `clang`, `libicu-dev`

Also Swift 4.0 has to be installed:

```bash
wget https://swift.org/builds/swift-4.0-release/ubuntu1604/swift-4.0-RELEASE/swift-4.0-RELEASE-ubuntu16.04.tar.gz
tar xzf swift-4.0-RELEASE-ubuntu16.04.tar.gz -C ~
export PATH="~/swift-4.0-RELEASE-ubuntu16.04/usr/bin:$PATH"
rm swift-4.0-RELEASE-ubuntu16.04.tar.gz
```

And the Java in-memory compiler has to be built:

```bash
cd onelang/FastCompile/Java
mvn compile
```

It also requires the GSON library to be put into the `FastCompile/Java/lib/` library (sorry for this deploy method). The [compile.sh](https://github.com/koczkatamas/onelang/blob/master/compile.sh) tries to automatize this process.

## Run the compiler backend

The compiler backend can be run by executing `python server.py` (requires Python 2).

This will provide the compiler backend HTTP server on the TCP port 8000.

You can now use the compilers by passing the address of your server as the `server` parameter to `ide.onelang.io`. Eg. https://ide.onelang.io/?server=https://onecompiler.example.com

### In-memory compilation

To make compilation faster, the following languages use in-memory compilation technology and provide their own HTTP server directly to the WebGUI:
* `Java` (TCP 8001)
* `TypeScript` / `JavaScript` (TCP 8002)
* `PHP` (TCP 8003)
* `Python` (TCP 8004)
* `Ruby` (TCP 8005)

The implementation of these servers can be found in the [FastCompile](https://github.com/koczkatamas/onelang/tree/master/FastCompile) subfolder