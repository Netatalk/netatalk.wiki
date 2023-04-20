When installing Netatalk on Macs running Mojave (10.14) onwards the dependencies are easily installed using Homebrew. To install Homebrew,  open Terminal and paste the following:

`/bin/bash -c "$(curl -fsS https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

**Then install the dependencies:**

`brew install berkeley-db libtool automake autoconf libevent libgcrypt mysql openssl@1.1 libressl pkg-config`

**Then clone the Netatalk repository and cd to that folder:**

`git clone https://github.com/Netatalk/netatalk.git`

`cd /path/to/netatalk/clone`

**The paths for your SSL and BDB installations can be found by typing:**

`brew --prefix berkeley-db`

`brew --prefix openssl@1.1` or `brew --prefix libressl`

**To compile run the following commands:**

`./bootstrap`

`./configure --with-ssl-dir=/path/to/openssl/installation --with-bdb=/path/to/bdb/installation`

`make`

**To install:**

`sudo make install`


