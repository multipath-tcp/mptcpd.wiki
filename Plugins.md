<!-- SPDX-License-Identifier: BSD-3-Clause
     Copyright (c) 2017-2019, Intel Corporation -->

## Overview
MPTCP path management in the Multipath TCP Daemon is implemented through plugins.  Concrete path management strategies implement the [`mptcpd` plugin API](https://intel.github.io/mptcpd/doc/html/plugin_8h.html).  One such example is the _single-subflow-per-interface_ [`sspi`](https://github.com/intel/mptcpd/blob/master/plugins/path_managers/sspi.c) reference plugin.

## Implementation
`mptcpd` leverages the Embedded Linux Library [plugin interface](https://git.kernel.org/pub/scm/libs/ell/ell.git/tree/ell/plugin.h) for its underlying plugin infrastructure, and consequently expects plugins to use the ELL plugin conventions.  At a basic level, this involves calling the ELL `L_PLUGIN_DEFINE()` macro with plugin-specific arguments, with the exception of the `symbol` argument which must be `MPTCPD_PLUGIN_DESC`.  At program start `mptcpd` will then load all plugins in the plugin directory, and call the `init` function used in the `L_PLUGIN_DEFINE()` macro.

### MPTCP Event Handlers
Plugins define each of the mptcpd plugin API functions found in the [`mptcpd_plugin_ops`](https://intel.github.io/mptcpd/doc/html/structmptcpd__plugin__ops.html), and register those path management operations with `mptcpd` in the plugin `init` function by the calling [`mptcpd_plugin_register_ops()`](https://intel.github.io/mptcpd/doc/html/plugin_8h.html) function.  These functions each correspond to a specific MPTCP event (e.g. _new connection_, _new subflow_, etc.) defined in the Linux kernel [MPTCP generic netlink API](https://github.com/intel/mptcpd/blob/master/include/linux/mptcp.h).

### MPTCP Commands
There are times when a plugin may need to alter MPTCP connections or subflows, such as explicitly advertising new network addresses.  `mptcpd` exposes a path management command API corresponding to the commands defined in the MPTCP generic netlink API that may be leveraged by plugins.  The path management command functions are declared in the [`<mptcpd/path_manager.h>`](https://intel.github.io/mptcpd/doc/html/include_2mptcpd_2path__manager_8h.html) header.

### MPTCP Network Monitoring
`mptcpd` monitors all MPTCP-cable network interfaces.  Plugins may examine those network interfaces, along with associated network addresses, by retrieving a pointer to the network monitor from the `mptcpd_pm_get_nm()` function found in the mptcpd path manager API defined in [`<mptcpd/path_manager.h>`](https://intel.github.io/mptcpd/doc/html/include_2mptcpd_2path__manager_8h.html).  Iteration over the monitored network interfaces may then be performed through the `mptcpd_nm_foreach_interface()` function declared in the [`<mptcpd/network_monitor.h>`](https://intel.github.io/mptcpd/doc/html/network__monitor_8h.html) header.

### Sample Boilerplate Plugin
A very basic implementation for `mptcpd` plugin `foo` could look like the following:
```c
#include <ell/ell.h>
#include <mptcpd/network_monitor.h>
#include <mptcpd/path_manager.h>
#include <mptcpd/plugin.h>

#define PLUGIN_NAME foo
#define PLUGIN_VERSION "1.0"

static void foo_new_connection(mptcpd_token_t token,
                               struct sockaddr const *laddr,
                               struct sockaddr const *raddr,
                               struct mptcpd_pm *pm)
{
    // Handle creation of new MPTCP connection.
}

static void foo_connection_established(
    mptcpd_token_t token,
    struct sockaddr const *laddr,
    struct sockaddr const *raddr,
    struct mptcpd_pm *pm)
{
    // Handle establishment of new MPTCP connection.
}

static void foo_connection_closed(mptcpd_token_t token,
                                  struct mptcpd_pm *pm)
{
    // Handle MPTCP connection closure.
}

static void foo_new_address(mptcpd_token_t token,
                            mptcpd_aid_t addr_id,
                            struct sockaddr const *addr,
                            struct mptcpd_pm *pm)
{
    // Handle address advertised by peer.
}

static void foo_address_removed(mptcpd_token_t token,
                                mptcpd_aid_t addr_id,
                                struct mptcpd_pm *pm)
{
    // Handle address no longer advertised by peer.
}

static void foo_new_subflow(mptcpd_token_t token,
                            struct sockaddr const *laddr,
                            struct sockaddr const *raddr,
                            bool backup,
                            struct mptcpd_pm *pm)
{
    // Handle new subflow added to the MPTCP connection.
}

static void foo_subflow_closed(mptcpd_token_t token,
                               struct sockaddr const *laddr,
                               struct sockaddr const *raddr,
                               bool backup,
                               struct mptcpd_pm *pm)
{
    // Handle new subflow closure.
}

static void foo_subflow_priority(mptcpd_token_t token,
                                 struct sockaddr const *laddr,
                                 struct sockaddr const *raddr,
                                 bool backup,
                                 struct mptcpd_pm *pm)
{
    // Handle change in subflow priority.
}

static struct mptcpd_plugin_ops const pm_ops = {
    .new_connection         = foo_new_connection,
    .connection_established = foo_connection_established,
    .connection_closed      = foo_connection_closed,
    .new_address            = foo_new_address,
    .address_removed        = foo_address_removed,
    .new_subflow            = foo_new_subflow,
    .subflow_closed         = foo_subflow_closed,
    .subflow_priority       = foo_subflow_priority
};

static int foo_init(void)
{
    static char const name[] = #PLUGIN_NAME;

    if (!mptcpd_plugin_register_ops(name, &pm_ops)) {
        l_error("Failed to initialize plugin '%s'.", name);
        
        return -1;
    }

    return 0;
}

static void foo_exit(void)
{
}

L_PLUGIN_DEFINE(MPTCPD_PLUGIN_DESC,
                PLUGIN_NAME,
                "foo path management plugin",
                PLUGIN_VERSION,
                L_PLUGIN_PRIORITY_DEFAULT,
                foo_init,
                foo_exit)
```

## Build
Mptcpd plugins should be built as shared libraries.  Autotool enabled plugins could use a `Makefile.am` snippet such as the following to build the "`foo`" plugin mentioned above:
```make
## Get default mptcpd plugin directory.
##
## Alternatively get the default mptcpd plugin directory in your
## configure script like so:
##     MPTCPD_PLUGINDIR=
##     PKG_CHECK_VAR([MPTCPD_PLUGINDIR], [mptcpd], [pkglibdir], ...)
## and replace the below $(shell ...) call with a configure script
## substitution.
plugindir := $(shell pkg-config --variable=pkglibdir mptcpd)
plugin_LTLIBRARIES = foo.la

foo_la_SOURCES = foo.c
foo_la_LDFLAGS = -no-undefined -module -avoid-version
foo_la_LIBADD  = $(top_builddir)/lib/libmptcpd.la
``` 

## Installation
Plugin binaries should be installed in the plugin directory specified in the `mptcpd` configuration file.  For example, plugins would be installed in the directory `/usr/lib/mptcpd` if the `mptcpd` configuration file found at `/etc/mptcpd/mptcpd.conf` contains an entry such as the following:
```ini
# ----------------
# Plugin directory
# ----------------
plugin-dir=/usr/lib/mptcpd
```
The exception to this rule is to install plugins in the directory provided in the `mptcpd` `--plugin-dir` command line option since it will override the directory specified in the configuration file.
