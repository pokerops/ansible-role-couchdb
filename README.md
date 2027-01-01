# wpninfra.couchdb

[![Build Status](https://github.com/wpnops/ansible-role-couchdb/workflows/ci/badge.svg)](https://github.com/wpnops/ansible-role-couchdb/actions)
[![Ansible Galaxy](http://img.shields.io/badge/ansible--galaxy-wpninfra.couchdb-blue.svg)](https://galaxy.ansible.com/wpninfra/couchdb/)

An [ansible role](https://galaxy.ansible.com/wpninfra/couchdb) to install and configure couchdb in standalone mode

## Role Variables

Please refer to the [defaults file](/defaults/main.yml) for an up to date list of input parameters.

## Dependencies

By default this role does not depend on any external roles. If any such dependency is required please [add them](/meta/main.yml) according to [the documentation](http://docs.ansible.com/ansible/playbooks_roles.html#role-dependencies)

## Example Playbook

- hosts: servers
  roles:
     - wpninfra.couchdb

## Testing

Tests run in [docker](https://www.docker.com) containers through the [pokerops/ansible-utils](https://github.com/pokerops/ansible-utils) devbox plugin, which provides every other tool. With docker and [devbox](https://www.jetify.com/devbox) installed:

```bash
devbox run -- just lint
devbox run -- just requirements test
MOLECULE_SCENARIO=restore MOLECULE_DOCKER_IMAGE=debian13 devbox run -- just test
```

The scenarios are `default`, `restore` and `users`. Each is tested against the following distributions:

  * Ubuntu 22.04, 24.04 and 26.04
  * Debian 12 and 13

## License

This project is licensed under the terms of the [MIT License](/LICENSE)
