<!--
SPDX-FileCopyrightText: 2020 - 2024 MDAD project contributors
SPDX-FileCopyrightText: 2020 - 2024 Slavi Pantaleev
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Julian-Samuel Gebühr
SPDX-FileCopyrightText: 2023 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2024 Thomas Miceli
SPDX-FileCopyrightText: 2024 - 2025 Suguru Hirahara

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up <ROLE_FRIENDLY_NAME>

This is an [Ansible](https://www.ansible.com/) role which installs [<ROLE_FRIENDLY_NAME>](<ROLE_URL>) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

See the project's [documentation](<ROLE_DOCS_URL>) to learn what <ROLE_FRIENDLY_NAME> does and why it might be useful to you.

## Prerequisites

To run an <ROLE_FRIENDLY_NAME> it is necessary to prepare an server.

If you are looking for an Ansible role for <ROLE_FRIENDLY_NAME>, you can check out [ansible-role-<ROLE_SLUG>](https://github.com/mother-of-all-self-hosting/ansible-role-<ROLE_SLUG>) maintained by the [Mother-of-All-Self-Hosting (MASH)](https://github.com/mother-of-all-self-hosting) team.

## Adjusting the playbook configuration

To enable <ROLE_FRIENDLY_NAME> with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# <ROLE_IDENTIFIER>                                                         #
#                                                                      #
########################################################################

<ROLE_IDENTIFIER>_enabled: true

########################################################################
#                                                                      #
# /<ROLE_IDENTIFIER>                                                        #
#                                                                      #
########################################################################
```

### Exposing the instance (optional)

By default, the <ROLE_FRIENDLY_NAME> is not exposed externally, as it is mainly intended to be used in the internal network, connected to the <ROLE_FRIENDLY_NAME> server.

To expose it to the internet, add the following configuration to your `vars.yml` file. Make sure to replace `example.com` with your own value.

```yaml
<ROLE_IDENTIFIER>_hostname: "example.com"

<ROLE_IDENTIFIER>_container_labels_traefik_enabled: true
```

After adjusting the hostname, make sure to adjust your DNS records to point the domain to your server.

**Note**: hosting <ROLE_FRIENDLY_NAME> under a subpath (by configuring the `<ROLE_IDENTIFIER>_path_prefix` variable) does not seem to be possible due to <ROLE_FRIENDLY_NAME>'s technical limitations.

>[!NOTE]
> When exposing the instance, it is recommended to consider to set a password (see [this section](<ROLE_DOCS_URL>configuration/additional-options/#password) for the necessary configuration) as well as enable a service for authentication such as [authentik](https://goauthentik.io/) and [Tinyauth](https://tinyauth.app) based on your use-case.

### Extending the configuration

There are some additional things you may wish to configure about the component.

Take a look at:

- [`defaults/main.yml`](../defaults/main.yml) for some variables that you can customize via your `vars.yml` file. You can override settings (even those that don't have dedicated playbook variables) using the `<ROLE_IDENTIFIER>_environment_variables_additional_variables` variable

See [the official documentation](<ROLE_DOCS_URL>configuration/) for a complete list of <ROLE_FRIENDLY_NAME>'s config options that you could put in `<ROLE_IDENTIFIER>_environment_variables_additional_variables`.

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, <ROLE_FRIENDLY_NAME> becomes available internally to other services on the same network. If the service is exposed to the internet, it becomes available at the specified hostname like `https://example.com`.

To get started, refer to [the documentation](<ROLE_DOCS_URL>) and other pages for guides about how to display pictures on devices.

## Troubleshooting

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu <ROLE_SLUG>` (or how you/your playbook named the service, e.g. `mash-<ROLE_SLUG>`).
