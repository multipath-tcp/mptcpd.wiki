This is a page for `mptcpd` maintainers.

# New version's TODO list

* Bump version in `configure.ac`
* Maybe update the `libtool` version in `configure.ac`
* Update the `NEWS` file
* Update the `AUTHORS` file
* Switch to the `main` branch and `git pull`
* Create a signed tag (`git tag -s vX && git push --tags`)
* Create the tarball (`git clean -ffdx -e ".*" && ./bootstrap && ./configure && make all check && make dist`)
* Sign the tarball (`gpg --armor --detach-sign mptcpd-*.tar.gz`)
* Update the `gh-pages` branch: rebase + generate doc + commit + check [website](https://mptcpd.mptcp.dev/doc/html/)
* Add info and tarball and [signature](https://wiki.debian.org/Creating%20signed%20GitHub%20releases) to the "[Releases](https://github.com/multipath-tcp/mptcpd/releases/new)" section on GitHub
* Email the MPTCP ML