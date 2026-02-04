# Ansible Playbooks Collection

Collection de playbooks Ansible pour l'automatisation d'infrastructure.

## ⚠️ Configuration Requise

Ces playbooks utilisent des variables Ansible. Vous devez créer votre propre fichier d'inventaire et de variables.

### Variables à définir

Créez un fichier `group_vars/all.yml` avec vos valeurs :

```yaml
# Hôtes cibles
ansible_host: "votre-serveur.example.com"
target_hosts: "groupe-serveurs"

# Credentials (utilisez Ansible Vault en production)
ansible_user: "votre-utilisateur"
vault_password: "{{ vault_ansible_password }}"

# Domaines et chemins
domain: "example.com"
custom_path: "/opt/votre/chemin"
```

### Utilisation d'Ansible Vault

Pour les données sensibles :

```bash
# Créer un fichier vault
ansible-vault create group_vars/vault.yml

# Éditer le vault
ansible-vault edit group_vars/vault.yml

# Exécuter avec vault
ansible-playbook playbook.yml --ask-vault-pass
```

## 📋 Playbooks Disponibles

Consultez chaque playbook pour sa documentation spécifique.

## 🚀 Utilisation

```bash
# Vérifier la syntaxe
ansible-playbook playbook.yml --syntax-check

# Mode dry-run
ansible-playbook playbook.yml --check

# Exécution
ansible-playbook playbook.yml -i inventory.yml
```

## 📝 License

MIT License - Libre d'utilisation et modification

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir une issue ou PR.

---

**Note**: Ces playbooks sont fournis tels quels. Testez toujours dans un environnement de développement avant la production.
