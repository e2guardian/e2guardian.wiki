# Prerequisites
Before you can compile from sources you need the standard development tools installed such as glibc, autoconf, automake, gcc, libadns1-dev and make.

If you are on a debian based distro you can install all the needed dependencies by referencing the one dansguardian uses by running the following command:

> apt-get build-dep dansguardian

For that to work you will need to have a source mirror in your _/etc/apt/sources.list_.

## Compile E2G

1. get the sources code either by downloading a tar from the [releases page](https://github.com/e2guardian/e2guardian/releases) or by cloning the repository ( git clone https://github.com/e2guardian/e2guardian.git )
2. cd into the e2guardian directory
3. run ./autogen.sh
4. ./configure '--prefix=/usr' '--enable-clamd=yes' '--with-proxyuser=e2guardian' '--with-proxygroup=e2guardian' '--sysconfdir=/etc' '--localstatedir=/var' '--enable-icap=yes' '--enable-commandline=yes' '--enable-email=yes' '--enable-ntlm=yes' '--enable-trickledm=yes' '--mandir=${prefix}/share/man' '--infodir=${prefix}/share/info' 'CXXFLAGS=-g -O2 -fstack-protector --param=ssp-buffer-size=4 -Wformat -Werror=format-security' 'LDFLAGS=-Wl,-z,relro' 'CPPFLAGS=-D_FORTIFY_SOURCE=2' 'CFLAGS=-g -O2 -fstack-protector --param=ssp-buffer-size=4 -Wformat -Werror=format-security' '--enable-pcre=yes' '--enable-dnsauth=yes' '--with-filedescriptors=16384' '--enable-sslmitm' (for debuggin purposes you can also add '--enable-segv-backtrace')
5. run _make_ , this will compile e2guardian
6. run _make install_ to install the e2guardian binaries

That's it, you should now have a working e2guardian binary.

## Get it running
At this point you have a working binary, but without a few more touches it won't actually start. Per settings above, e2g has been configured to run as the user e2guardian. If the user is absent on your system e2g won't start. How to create a new user is beyond the scope of this doc, but be sure to do so or change the config options above and recompile.

Furthermore by default e2g will try to log to /var/log/e2guardian/access.log . That directory won't exist so you need to create it.

## Additional tidbits
If you want e2g to start at boot see the _data/scripts_ directory in the repository. You may also want to install the logrotate config file so that your logs will be rotated.