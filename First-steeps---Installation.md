## 1 - e2guardian compilation

You need the standard development tools installed such as glibc, autoconf, automake, gcc, libadns1-dev and make

./configure '--prefix=/usr' '--enable-clamd=yes' '--with-proxyuser=e2guardian' '--with-proxygroup=e2guardian' '--sysconfdir=/etc' '--localstatedir=/var' '--enable-icap=yes' '--enable-commandline=yes' '--enable-email=yes' '--enable-ntlm=yes' '--enable-trickledm=yes' '--mandir=${prefix}/share/man' '--infodir=${prefix}/share/info' 'CXXFLAGS=-g -O2 -fstack-protector --param=ssp-buffer-size=4 -Wformat -Werror=format-security' 'LDFLAGS=-Wl,-z,relro' 'CPPFLAGS=-D_FORTIFY_SOURCE=2' 'CFLAGS=-g -O2 -fstack-protector --param=ssp-buffer-size=4 -Wformat -Werror=format-security' '--enable-pcre=yes' '--with-filedescriptors=1000' '--enable-dnsauth=yes' '--enable-refererexception=yes' && make

Run make install to create the directory structure, install all the files in the chosen paths and set permissions as appropriate.

## 2 - replace dansguardian 

1 - compil e2guardian without make install 

2 - Put the entire directory on the destination machine

3 - run the script in migration_installation directoy

You need to migrate some configurations, the new rule is - **all the filtering options are now in e2guardianfx.conf** - e2guardian.conf is present only for the engine options.

