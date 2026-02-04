# Windows Disk Extension Role

## 🎯 Description

Rôle Ansible sécurisé pour supprimer la partition Recovery Windows et étendre le disque C: avec toutes les protections nécessaires.

## ⚠️ AVERTISSEMENT

Cette opération modifie les partitions du disque système. Bien que le rôle contienne de nombreuses protections, **utilisez-le avec précaution** et toujours en mode **dry-run** d'abord.

## 🛡️ Sécurités Intégrées

### Protections Automatiques

1. **Mode Dry-Run par défaut** - Simule l'opération sans rien modifier
2. **Validation manuelle** - Empêche l'exécution automatique accidentelle
3. **Vérification OS** - Valide qu'il s'agit bien d'un Windows
4. **Détection DC** - Refuse l'opération sur les contrôleurs de domaine
5. **Vérification santé disque** - Vérifie que le disque est "Healthy"
6. **Validation partition Recovery** - S'assure que c'est bien une partition Recovery
7. **Taille minimale** - Vérifie que la partition fait au moins 300 MB
8. **Sauvegarde BCD** - Exporte le bootloader avant modification
9. **Export configuration** - Sauvegarde complète de la config disques
10. **Point de restauration** - Crée un restore point système
11. **Vérification post-opération** - Valide l'espace libre final

### Rollback Possible

En cas de problème :
```powershell
# Restaurer le BCD
bcdedit /import C:\Temp\DiskBackup\BCD_Backup_XXXXX.bak

# Restaurer le système
rstrui.exe
# Sélectionner le point "Before Disk Extension"
```

## 📋 Prérequis

- Windows Server 2012 R2 ou supérieur
- WinRM configuré et fonctionnel
- Droits administrateur
- PowerShell 4.0+

## 🔧 Variables

### Variables de Sécurité (defaults/main.yml)

```yaml
# Mode simulation (TOUJOURS tester en dry-run d'abord!)
windows_disk_dry_run: true

# Validation manuelle requise
windows_disk_require_validation: true

# Disque cible
windows_disk_target_drive: "C"

# Taille minimale de la partition Recovery (GB)
windows_disk_min_recovery_size_gb: 0.3

# Sauvegardes
windows_disk_backup_bootloader: true
windows_disk_backup_path: 'C:\Temp\DiskBackup'

# Point de restauration système
windows_disk_create_restore_point: true

# Espace libre minimum après extension (GB)
windows_disk_min_free_space_after_gb: 10

# Refuser sur les DC
windows_disk_skip_domain_controllers: true
```

## 🚀 Utilisation

### Étape 1 : Test en Dry-Run (OBLIGATOIRE)

Créer un playbook de test :

```yaml
---
- name: Test Windows Disk Extension (Dry-Run)
  hosts: windows_servers
  gather_facts: yes
  
  roles:
    - role: windows_extend_disk
      # Mode simulation - ne modifie RIEN
      windows_disk_dry_run: true
```

Exécuter :
```bash
ansible-playbook test_disk_extension.yml -i inventory_windows.yml
```

**Résultat attendu** : Affiche ce qui SERAIT fait sans rien modifier

### Étape 2 : Exécution Réelle (après validation)

```yaml
---
- name: Extend Windows C Drive (PRODUCTION)
  hosts: windows_servers
  gather_facts: yes
  
  roles:
    - role: windows_extend_disk
      # MODE PRODUCTION
      windows_disk_dry_run: false
      # Avec toutes les sauvegardes
      windows_disk_backup_bootloader: true
      windows_disk_create_restore_point: true
```

### Étape 3 : Vérification Post-Extension

```yaml
---
- name: Verify Disk Extension
  hosts: windows_servers
  gather_facts: no
  tasks:
    - name: Check C drive status
      win_shell: |
        Get-Volume -DriveLetter C | Select-Object DriveLetter, 
          @{N='SizeGB';E={[math]::Round($_.Size/1GB,2)}},
          @{N='FreeGB';E={[math]::Round($_.SizeRemaining/1GB,2)}},
          HealthStatus | Format-List
      register: disk_status
    
    - debug:
        msg: "{{ disk_status.stdout_lines }}"
```

## 📊 Exemple de Sortie

### Mode Dry-Run
```
TASK [windows_extend_disk : [DRY-RUN] Simuler la suppression] 
ok: [WIN-SERVER01] => 
  msg:
  - === MODE SIMULATION ===
  - 'Les actions suivantes SERAIENT exécutées:'
  - '1. Suppression de la partition Recovery (Disque 0, Partition 4)'
  - '2. Extension du volume C: pour utiliser l''espace libéré'
  - '3. Gain d''espace estimé: 0.53 GB'
```

### Mode Production
```
TASK [windows_extend_disk : [PRODUCTION] Supprimer la partition Recovery]
changed: [WIN-SERVER01]

TASK [windows_extend_disk : [PRODUCTION] Étendre le volume C]
changed: [WIN-SERVER01]

TASK [windows_extend_disk : [VERIFY] Afficher l'état final]
ok: [WIN-SERVER01] =>
  msg:
  - === DISQUE C: ÉTAT FINAL ===
  - 'Espace libre: 45.2 GB'
  - 'Taille totale: 120.5 GB'
  - 'Gain total: 0.53 GB'
  - 'État santé: Healthy'
```

## 🔍 Détails Techniques

### Ce que fait le rôle

1. **Vérifications préliminaires**
   - Vérifie l'OS Windows
   - Détecte si c'est un DC
   - Liste toutes les partitions
   - Identifie la partition Recovery

2. **Sauvegardes**
   - Export BCD (bootloader)
   - Export configuration disques complète
   - Création point de restauration système

3. **Opération**
   - Génère un script diskpart
   - Supprime la partition Recovery via diskpart
   - Étend le volume C: au maximum disponible

4. **Vérifications**
   - Confirme la suppression de la Recovery
   - Vérifie la nouvelle taille du C:
   - Contrôle l'espace libre final

### Fichiers créés sur le serveur

```
C:\Temp\DiskBackup\
├── BCD_Backup_1738675200.bak
├── DiskConfiguration_1738675200.txt
└── diskpart_delete_recovery.txt
```

## ⚠️ Limitations et Précautions

### NE PAS utiliser ce rôle si :
- ❌ Le serveur est un contrôleur de domaine (sauf override)
- ❌ Le disque n'est pas en état "Healthy"
- ❌ La partition Recovery contient des données importantes
- ❌ Vous n'avez pas testé en dry-run d'abord
- ❌ Vous n'avez pas de sauvegarde complète du serveur

### Situations particulières

**Si la partition Recovery est nécessaire :**
Certains serveurs utilisent la partition Recovery pour le démarrage en mode WinRE. Vérifiez avec :
```powershell
reagentc /info
```

Si "Windows RE status: Enabled", désactivez d'abord :
```powershell
reagentc /disable
```

## 🐛 Dépannage

### La partition Recovery n'est pas détectée
```powershell
# Vérifier manuellement
Get-Partition | Where-Object { $_.Type -eq 'Recovery' }
```

### L'extension du C: échoue
```powershell
# Vérifier l'espace disponible
$part = Get-Partition -DriveLetter C
Get-PartitionSupportedSize -DiskNumber $part.DiskNumber -PartitionNumber $part.PartitionNumber
```

### Restaurer le bootloader
```powershell
# Depuis le backup créé
bcdedit /import C:\Temp\DiskBackup\BCD_Backup_XXXXX.bak
```

## 📝 Logs

Les logs sont créés à : `C:\Temp\DiskExtension.log` (si activé)

## 🔐 Sécurité WinRM

Configuration WinRM recommandée :

```yaml
# inventory_windows.yml
windows_servers:
  hosts:
    WIN-SERVER01:
      ansible_host: {{ ansible_host }}
  vars:
    ansible_connection: winrm
    ansible_winrm_transport: kerberos  # ou ntlm
    ansible_winrm_server_cert_validation: validate
    ansible_port: 5986
```

## 📚 Références

- [Windows Diskpart Documentation](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/diskpart)
- [PowerShell Storage Cmdlets](https://docs.microsoft.com/en-us/powershell/module/storage/)

## ✍️ Auteur

Vincent Tisseront - AR Systems

## 📄 License

Propriétaire
