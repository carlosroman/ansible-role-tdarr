# Ansible Role: Tdarr

[![CI](https://github.com/carlosroman/ansible-role-tdarr/actions/workflows/ci.yml/badge.svg)](https://github.com/carlosroman/ansible-role-tdarr/actions/workflows/ci.yml)

Installs and configures [Tdarr](https://tdarr.io/), a cross-platform audio/video
library analytics and transcode/remux automation tool. The role downloads the
official Tdarr Server and Node module ZIPs from `storage.tdarr.io` for a pinned
version, verifies them against the upstream SHA-256 release manifests, and manages
each module as a systemd service. The proprietary `Tdarr_Updater` binary is not
required.

## Requirements

The role extracts Tdarr release ZIP archives and therefore requires the `unzip`
command on the managed host. It deliberately does not install it:

- Debian/Ubuntu: `apt install unzip`
- RedHat/Rocky/Amazon Linux: `dnf install unzip`

## Role Variables

Available variables are listed below, along with their default values (see `defaults/main.yml`).

| Variable | Default | Description |
|----------|---------|-------------|
| `tdarr_state` | `started` | Desired state of the Tdarr services: `started`, `stopped`, or `absent`. `absent` stops and disables the services, removes the systemd units and module folders, but keeps `configs/`, `logs/` and server data in `tdarr_dir`. |
| `tdarr_version` | `3.12.00` | Tdarr release to install, e.g. `3.12.00`. The role re-installs and (if running) restarts the modules when this changes. |
| `tdarr_base_url` | `https://storage.tdarr.io/versions` | Base URL of the official Tdarr release storage. Module ZIPs and their `<Module>.zip.manifest.json` checksum manifests are fetched from `{{ tdarr_base_url }}/{{ tdarr_version }}/<platform_arch>/`. |
| `tdarr_dir` | `/opt/tdarr` | Tdarr installation root. Tdarr keeps its module folders (`Tdarr_Server/`, `Tdarr_Node/`) plus `configs/`, `logs/` and `server/` (database) here. |
| `tdarr_user` | `tdarr` | System user the services run as. |
| `tdarr_group` | `tdarr` | System group for the above. |
| `tdarr_server_enabled` | `true` | Install and manage the Tdarr Server module (`tdarr-server.service`). Setting `false` stops/disables the service, removes its unit and module folder. |
| `tdarr_node_enabled` | `true` | Install and manage the Tdarr Node module (`tdarr-node.service`). Setting `false` stops/disables the service, removes its unit and module folder. |
| `tdarr_server_api_port` | `8266` | Port the Server listens on for Node/API communication (`serverPort`). Passed as a systemd `Environment=` variable, which takes precedence over Tdarr's JSON config. |
| `tdarr_web_ui_port` | `8265` | Port of the Tdarr web UI (`webUIPort`). Passed as a systemd `Environment=` variable. |
| `tdarr_node_server_url` | `http://127.0.0.1:{{ tdarr_server_api_port }}` | URL the Node connects to (`serverURL`). Change this when the Node should attach to a Server on another host. |
| `tdarr_server_environment` | `{}` | Extra environment variables for the Server service as a dict, e.g. `{ logLevel: DEBUG }`. Rendered as additional `Environment=` lines. |
| `tdarr_node_environment` | `{}` | Extra environment variables for the Node service as a dict, e.g. `{ transcodecpuWorkers: "2" }`. |
| `tdarr_checksum_overrides` | `{}` | Manual SHA-256 checksums keyed by module name, e.g. `{ Tdarr_Server: "abc...", Tdarr_Node: "def..." }`. By default the checksums are fetched from the upstream `<Module>.zip.manifest.json` files. |

The platform build (`linux_x64` or `linux_arm64`) is detected automatically from
the target architecture (see `vars/main.yml`).

## Dependencies

None.

## Example Playbook

    - hosts: servers
      roles:
        - role: carlosroman.tdarr

To stop the services without uninstalling:

    - hosts: servers
      roles:
        - role: carlosroman.tdarr
          tdarr_state: stopped

To remove the binaries and services but keep Tdarr's configuration and data:

    - hosts: servers
      vars:
        tdarr_state: absent
      roles:
        - role: carlosroman.tdarr

## License

MIT

## Author Information

Carlos Roman ([@carlosroman](https://github.com/carlosroman)), Cliche Solutions Ltd
