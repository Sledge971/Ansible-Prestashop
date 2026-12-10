# Deploiement automatisé de PrestaShop + MySQL avec Ansible

Deux rôles Ansible distincts, orchestrés par un playbook, pour déployer :

- **MySQL/MariaDB** sur le groupe `[db]` : serveur installé, écoute réseau activée
  sur le port **3306**, utilisateur **root** avec mot de passe et accès distant
  (`root@%`), base `prestashop` créée, pare-feu ouvert si ufw/firewalld présent.
- **PrestaShop** sur le groupe `[web]` : Apache + PHP + extensions requises,
  vhost HTTP sur le port **80**, téléchargement et extraction de PrestaShop,
  puis **installation automatique via l'installateur CLI** (`install/index_cli.php`)
  connecté à la base MySQL.

## Arborescence

```
prestashop-ansible/
├── ansible.cfg                  # configuration Ansible (inventaire, become)
├── site.yml                     # playbook d'orchestration
├── requirements.yml             # collections requises (community.mysql, ...)
├── inventory/
│   ├── hosts.ini                # inventaire multi-machines ([web] / [db])
│   ├── local.ini                # inventaire tout-en-un pour tests locaux
│   └── group_vars/all.yml       # variables communes (DB, ports)
├── roles/
│   ├── mysql/
│   │   ├── defaults/main.yml
│   │   ├── handlers/main.yml
│   │   ├── meta/main.yml
│   │   └── tasks/main.yml
│   └── prestashop/
│       ├── defaults/main.yml
│       ├── handlers/main.yml
│       ├── meta/main.yml
│       ├── tasks/main.yml
│       └── templates/prestashop.conf.j2
└── tests/
    └── test_results.txt         # logs d'exécution
```

## Prérequis

- Ansible >= 2.14 sur la machine de contrôle
- `ansible-galaxy collection install -r requirements.yml`
- Accès SSH + sudo sur les cibles (ici `become: true`, méthode sudo)

## Utilisation

```bash
# 1. Adapter inventory/hosts.ini (IP de vos machines web et db)
# 2. (Recommandé) chiffrer les mots de passe :
ansible-vault encrypt inventory/group_vars/all.yml

# 3. Installer les collections puis lancer le playbook :
ansible-galaxy collection install -r requirements.yml
ansible-playbook site.yml -i inventory/hosts.ini

# Tout-en-un sur une seule machine (tests) :
ansible-playbook site.yml -i inventory/local.ini

# Lancer un seul rôle :
ansible-playbook site.yml -i inventory/hosts.ini --tags mysql
ansible-playbook site.yml -i inventory/hosts.ini --tags prestashop
```

Le playbook est **idempotent** : relancer `site.yml` ne réinstalle pas
PrestaShop (l'installateur CLI ne s'exécute que si
`config/settings.inc.php` est absent).

## Connexion web <-> base de données

- Le rôle **mysql** configure `bind-address = 0.0.0.0`, ouvre le port **3306**
  et crée `root@%` avec les droits `ALL,GRANT` : le serveur web peut se
  connecter à distance.
- Le rôle **prestashop** attend que `db:3306` soit joignable (module
  `wait_for`) avant l'installation, puis passe l'hôte/port de la base à
  l'installateur CLI. Par défaut l'hôte est déduit de l'inventaire
  (premier hôte du groupe `[db]`), surchargeable avec
  `-e prestashop_db_host=<ip>`.

## Surcharge des variables

Toutes les variables sont dans `roles/*/defaults/main.yml` et
`inventory/group_vars/all.yml` : version de PrestaShop, nom de la base,
identifiants, ports, domaine, compte administrateur de la boutique, etc.
En production, placez les secrets dans **ansible-vault**.
