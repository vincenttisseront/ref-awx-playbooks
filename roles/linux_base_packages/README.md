# Linux Base Packages Role

Rôle Ansible pour installer automatiquement les paquets essentiels sur un nouveau serveur Linux multi-usage.

## Description

Ce rôle installe un ensemble complet de paquets de base pour les serveurs Linux, incluant :
- Outils réseau (curl, wget, net-tools, nmap, tcpdump...)
- Outils de monitoring (htop, atop, iotop, sysstat...)
- Éditeurs (vim, nano)
- Outils de développement (git, gcc, make...)
- Utilitaires système (tmux, screen, jq, rsync...)

## Distributions supportées

- Debian 11/12
- Ubuntu 20.04/22.04/24.04
- RedHat/CentOS 7/8/9
- Rocky Linux 8/9
- AlmaLinux 8/9
- SUSE/openSUSE

## Variables

### Variables de configuration

| Variable | Défaut | Description |
|----------|--------|-------------|
| `linux_base_packages_update_cache` | `true` | Mise à jour du cache avant installation |
| `linux_base_packages_cache_valid_time` | `3600` | Durée de validité du cache (secondes) |
| `linux_base_packages_install_retries` | `3` | Nombre de tentatives en cas d'échec |
| `linux_base_packages_install_delay` | `5` | Délai entre les tentatives (secondes) |
| `linux_base_packages_install` | `true` | Active/désactive l'installation |

### Personnalisation des paquets

Tu peux modifier `linux_base_packages_packages_map` dans [defaults/main.yml](defaults/main.yml) ou le surcharger dans ton inventaire :

```yaml
linux_base_packages_packages_map:
  Debian:
    - curl
    - wget
    - htop
    # ... tes paquets
```

## Utilisation

### Playbook de base

```yaml
---
- name: Install base packages
  hosts: all
  become: true
  roles:
    - linux_base_packages
```

### Avec tags

```bash
# Installation complète
ansible-playbook linux_install_base_packages.yml

# Mise à jour du cache uniquement
ansible-playbook linux_install_base_packages.yml --tags cache

# Installation sans cache update
ansible-playbook linux_install_base_packages.yml --skip-tags cache
```

### Variables d'inventaire

```yaml
# group_vars/all.yml
linux_base_packages_cache_valid_time: 7200
linux_base_packages_install_retries: 5

# group_vars/debian.yml
linux_base_packages_packages_map:
  Debian:
    - curl
    - wget
    - htop
    - custom-package
```

## Tags disponibles

- `linux_base_packages` : Toutes les tâches du rôle
- `packages` : Toutes les tâches liées aux paquets
- `cache` : Mise à jour du cache uniquement
- `install` : Installation des paquets uniquement

## Exemples avancés

### Désactiver l'installation (dry-run)

```yaml
- hosts: all
  become: true
  roles:
    - role: linux_base_packages
      vars:
        linux_base_packages_install: false
```

### Ajouter des paquets personnalisés

```yaml
- hosts: webservers
  become: true
  vars:
    linux_base_packages_packages_map:
      Debian:
        - "{{ default_packages }}"
        - nginx
        - php-fpm
  roles:
    - linux_base_packages
```

## Paquets inclus par défaut

### Debian/Ubuntu
- **Core**: ca-certificates, apt-transport-https, gnupg
- **Network**: curl, wget, net-tools, iproute2, dnsutils, nmap, telnet
- **Monitoring**: htop, atop, iotop, sysstat, lsof, strace, tcpdump
- **Files**: rsync, tree, unzip, zip, bzip2, xz-utils, p7zip-full
- **Dev**: git, make, gcc, g++, build-essential
- **Utils**: jq, tmux, screen, bash-completion, vim, nano

### RedHat/CentOS
- Équivalent aux paquets Debian avec noms adaptés (bind-utils, vim-enhanced, etc.)

### SUSE
- Équivalent aux paquets Debian/RedHat avec noms adaptés

## Licence

MIT

## Auteur

Vincent
