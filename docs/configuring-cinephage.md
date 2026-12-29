<!--
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2020-2024 MDAD project contributors
SPDX-FileCopyrightText: 2020-2024 Slavi Pantaleev
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Alejandro AR
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Julian-Samuel Gebühr
SPDX-FileCopyrightText: 2023 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2024 Sergio Durigan Junior
SPDX-FileCopyrightText: 2024 Thomas Miceli
SPDX-FileCopyrightText: 2024-2026 Suguru Hirahara
SPDX-FileCopyrightText: 2026 spatterlight

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up Cinephage

This is an [Ansible](https://www.ansible.com/) role which installs [Cinephage](https://github.com/Cinephage/Cinephage) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

Cinephage manages movies and TV shows in a single application: it searches indexers, sends releases to download clients, imports and renames the files, and fetches subtitles. It can also stream through `.strm` files and manage Live TV.

See the project's [documentation](https://docs.cinephage.net/) to learn what Cinephage does and why it might be useful to you.

## Adjusting the playbook configuration

To enable Cinephage with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# cinephage                                                            #
#                                                                      #
########################################################################

cinephage_enabled: true

########################################################################
#                                                                      #
# /cinephage                                                           #
#                                                                      #
########################################################################
```

### Set the hostname

To enable Cinephage you need to set the hostname as well. To do so, add the following configuration to your `vars.yml` file. Make sure to replace `example.com` with your own value.

```yaml
cinephage_hostname: "example.com"
```

After adjusting the hostname, make sure to adjust your DNS records to point the domain to your server.

**Note**: hosting Cinephage under a subpath (by configuring the `cinephage_path_prefix` variable) does not seem to be possible due to Cinephage's technical limitations.

### Set the secret key

You also need to set a secret key, which Cinephage uses to sign sessions and encrypt API keys and credentials. To do so, add the following configuration to your `vars.yml` file. Make sure to replace `YOUR_SECRET_KEY_HERE` with your own value, generated with `pwgen -s 64 1` or in another way.

```yaml
cinephage_environment_variables_better_auth_secret: YOUR_SECRET_KEY_HERE
```

Keep a copy of it: changing it later signs every user out and makes the credentials Cinephage stores unreadable.

### Mounting additional data directories (optional)

To give Cinephage access to your media library and downloads, add the following configuration to your `vars.yml` file (adapt to your needs):

```yaml
cinephage_container_additional_volumes_custom:
  - type: bind
    src: /path/on/the/host
    dst: /data
```

Keep the media library and the download client's directory inside this one directory, so that Cinephage can import downloads with hardlinks instead of copies. The service runs as `cinephage_uid`/`cinephage_gid`, which needs write access to it.

### Create the first account promptly

To use Cinephage you need to create the owner account on the browser.

>[!IMPORTANT]
> Since Cinephage serves an unauthenticated setup page at `/setup` until its first account exists, it is recommended to create the account immediately after the installation. If the hostname is public and you cannot do that right away, you should consider to put the service behind HTTP Basic authentication by adding the following configuration to your `vars.yml` file:
>
> ```yaml
> cinephage_container_labels_traefik_middleware_basic_auth_enabled: true
> cinephage_container_labels_traefik_middleware_basic_auth_users: YOUR_HTPASSWD_LINE_HERE
> ```

### Configuring trusted reverse proxies (optional)

Cinephage determines the actual client IP address from `X-Forwarded-For` / `X-Real-IP` headers only if the request comes from a trusted reverse proxy (refer to [`TRUSTED_PROXY_ADDRESSES`](https://docs.cinephage.net/reference/environment-variables/)).

Since this role typically runs Cinephage behind a reverse proxy (e.g. Traefik) on a container network, it trusts the loopback and all private (RFC1918) address ranges by default.

To adjust the list of trusted proxies, add the following configuration to your `vars.yml` file (adapt to your needs):

```yaml
cinephage_environment_variables_trusted_proxy_addresses:
  - 127.0.0.0/8
  - ::1/128
```

### Extending the configuration

There are some additional things you may wish to configure about the service.

Take a look at:

- [`defaults/main.yml`](../defaults/main.yml) for some variables that you can customize via your `vars.yml` file. You can override settings (even those that don't have dedicated playbook variables) using the `cinephage_environment_variables_additional_variables` variable

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, Cinephage becomes available at the specified hostname like `https://example.com`. On its first start it downloads a browser it uses for solving captchas (about 1.3 GB), so this may take several minutes.

## Troubleshooting

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu cinephage` (or how you/your playbook named the service, e.g. `mash-cinephage`).

#### Increase logging verbosity

If you want to increase the verbosity, add the following configuration to your `vars.yml` file:

```yaml
cinephage_environment_variables_log_level: debug
