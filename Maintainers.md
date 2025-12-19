This is a page for `mptcpd` maintainers.

# New version's TODO list

* Bump version in `configure.ac`
* Maybe update the `libtool` version in `configure.ac`
* Update the `NEWS` file
* Update the `AUTHORS` file
* Create a signed tag (`git tag -s vX && git push $_`)
* Update the `gh-pages` branch: rebase + generate doc + commit + check [website](https://mptcpd.mptcp.dev/doc/html/)
* Add info to the "[Releases](https://github.com/multipath-tcp/mptcpd/releases/new)" section on GitHub
* Upload the tarball (`make dist` from a clean `main` branch) + [signature](https://wiki.debian.org/Creating%20signed%20GitHub%20releases) (`gpg --armor --detach-sign mptcpd-*.tar.gz`)
* Email the MPTCP ML