nrfutil-core documentation
==========================

nRF Util quick guide
====================

nRF Util is the unified command line utility for Nordic products.

nRF Util's `core` module provides the framework and integration for all
commands supported in the utility. For more information, see the
[Distribution
model](https://docs.nordicsemi.com/r/bundle/nrfutil/page/readme.html/distribution-model)
page in the nRF Util documentation.

Syntax
------

To see the complete list of subcommands and available options, run
`nrfutil --help`.

Basic usage
-----------

Device and tooling features are delivered as installable commands from
the central package registry. Each command provides its own set of
command line options and features. For step-by-step guides, see [Basic
commands and
help](https://docs.nordicsemi.com/r/bundle/nrfutil/page/guides/getting_started.html)
and [Installing and upgrading nRF Util
commands](https://docs.nordicsemi.com/r/bundle/nrfutil/page/guides/installing_commands.html).

-   List commands available for installation with `nrfutil search`:

        nrfutil search

-   Install a command (for example, `device`) with `nrfutil install`:

        nrfutil install device

    To run a command you have installed, run `nrfutil <name_of_command>`
    (in this case, `nrfutil device`).

-   Upgrade the nRF Util core module with `nrfutil self-upgrade`:

        nrfutil self-upgrade
