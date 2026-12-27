# GLPI sous Docker, relié à Active Directory en LDAPS

Déploiement d'une solution ITSM complète pour **ITEtude** dans un laboratoire personnel : GLPI et MySQL en conteneurs, authentification centralisée sur un Windows Server 2025, gestion du parc, tickets avec SLA et statistiques.

![Tableau de bord de l'assistance GLPI](docs/images/tableau-de-bord-assistance.png)

**[Lire le rapport complet (PDF)](docs/Rapport_final_GLPI_ITEtude.pdf)** : chaque étape, les commandes, les tests de validation et la théorie associée.

## Sommaire

- [Ce que fait le projet](#ce-que-fait-le-projet)
- [Architecture](#architecture)
- [Démarrage rapide](#démarrage-rapide)
- [Liaison avec Active Directory](#liaison-avec-active-directory)
- [Aperçu](#aperçu)
- [Difficultés rencontrées](#difficultés-rencontrées)
- [Sauvegarde et restauration](#sauvegarde-et-restauration)
- [Limites et perspectives](#limites-et-perspectives)

## Ce que fait le projet

| Domaine | Réalisation |
|---|---|
| Déploiement | GLPI 12.0.3 et MySQL 26.10.0 avec Docker Compose, versions figées, données dans des volumes |
| Organisation | Entité ITEtude, 4 départements, 5 comptes, profils selon le moindre privilège |
| Annuaire | Domaine `ad.itetude.com`, autorité de certification interne (AD CS), authentification en LDAPS |
| Parc | 14 équipements et 3 logiciels, avec lieux, statuts et responsables |
| Support | 5 catégories, 4 SLA en heures ouvrées, 2 règles d'attribution automatique |
| Interventions | Suivis, tâches, planning, mise en attente, validation d'achat, clôture |
| Pilotage | Tableaux de bord, statistiques et [export CSV](docs/exemples/export_tickets.csv) |

> Les équipements et les tickets sont des données de démonstration, à l'exception des machines `UBUNTU-SR` et `SRV-DC01`, qui sont celles du laboratoire.

## Architecture

```mermaid
flowchart LR
    U[Navigateur] -->|HTTP 8080| G
    subgraph H[Hôte Ubuntu 26.04 LTS]
        subgraph D[Docker Engine]
            G[GLPI 12.0.3] -->|3306, réseau interne| B[(MySQL 26.10.0)]
        end
        subgraph V[VM VirtualBox]
            A[SRV-DC01<br/>Windows Server 2025<br/>AD DS, DNS, AD CS]
        end
    end
    G -->|LDAPS 636| A
```

| Fichier | Rôle |
|---|---|
| [`docker-compose.yml`](docker-compose.yml) | Services GLPI et MySQL, volumes, port, nom du contrôleur de domaine |
| [`.env.example`](.env.example) | Modèle des paramètres de la base de données |
| [`ldap.conf`](ldap.conf) | Impose la vérification du certificat du serveur LDAP |
| [`ITEtude-Root-CA.pem`](ITEtude-Root-CA.pem) | Certificat **public** de l'autorité de certification du laboratoire |
| [`php-itetude.ini`](php-itetude.ini) | Expiration des sessions inactives au bout d'une heure |
| [`docs/`](docs/) | Rapport, captures et exemple d'export |

## Démarrage rapide

Prérequis : Docker Engine avec le plugin Compose, et le port 8080 libre.

1. Récupérer le dépôt, puis se placer dans son dossier.
2. Créer le fichier `.env` et y remplacer le mot de passe :

   ```bash
   cp .env.example .env
   chmod 600 .env
   nano .env
   ```

3. Démarrer les conteneurs :

   ```bash
   docker compose up -d
   docker compose logs -f glpi
   ```

4. Ouvrir <http://localhost:8080>. Au premier démarrage, GLPI installe seul sa base de données.
5. Se connecter avec `glpi` / `glpi`, puis **changer immédiatement ce mot de passe** et supprimer ou sécuriser les autres comptes par défaut (`tech`, `normal`, `post-only`).

GLPI fonctionne sans Active Directory, avec ses comptes internes. La section suivante est facultative.

## Liaison avec Active Directory

Pour utiliser votre propre domaine :

1. Installer AD CS sur le contrôleur de domaine, puis exporter le certificat de l'autorité au format PEM.
2. Remplacer le contenu de `ITEtude-Root-CA.pem` par ce certificat.
3. Dans `docker-compose.yml`, adapter `extra_hosts` au nom et à l'adresse du contrôleur de domaine. Le nom doit être celui du certificat : une connexion par adresse IP serait refusée.
4. Recréer le conteneur : `docker compose up -d --force-recreate glpi`.
5. Déclarer l'annuaire dans **Configuration > Authentification > Annuaire LDAP** :

| Paramètre | Valeur dans le laboratoire |
|---|---|
| Serveur | `ldaps://srv-dc01.ad.itetude.com` |
| Port | `636` |
| BaseDN | `OU=ITEtude,DC=ad,DC=itetude,DC=com` |
| Compte de liaison | `svc-glpi@ad.itetude.com` (compte dédié, sans privilège) |
| Champ de l'identifiant | `samaccountname` |
| Champ de synchronisation | `objectguid` |

Le filtre de connexion écarte le compte de service et les comptes désactivés :

```text
(&(objectClass=user)(objectCategory=person)(!(sAMAccountName=svc-glpi))(!(userAccountControl:1.2.840.113556.1.4.803:=2)))
```

![Test de l'annuaire réussi dans GLPI](docs/images/test-annuaire-ldap.png)

Désactiver un compte dans Active Directory bloque toute nouvelle connexion à GLPI. Une session déjà ouverte reste toutefois active jusqu'à sa déconnexion ou son expiration.

## Aperçu

### Parc informatique

![Tableau de bord du parc](docs/images/tableau-de-bord-parc.png)

### Tickets, priorités et échéances

Les règles métier attribuent le groupe et les SLA selon la priorité. Le ticket en retard apparaît en rouge.

![Liste des tickets](docs/images/liste-tickets.png)

### Une intervention de bout en bout

![Suivi, tâches et solution d'un ticket](docs/images/ticket-intervention.png)

<details>
<summary><strong>Voir les autres captures</strong></summary>

**Les 14 équipements du parc**
![Vue globale du parc](docs/images/parc-global.png)

**Les quatre SLA**
![SLA du support](docs/images/sla.png)

**Le planning du technicien**
![Planning](docs/images/planning.png)

**Les statistiques par catégorie**
![Statistiques par catégorie](docs/images/statistiques-categories.png)

**Le certificat délivré au contrôleur de domaine par AD CS**
![Console AD CS](docs/images/adcs-certificat.png)

**GLPI au premier démarrage, avec ses données de démonstration**
![Premier démarrage de GLPI](docs/images/premier-demarrage.png)

</details>

## Difficultés rencontrées

### Port 80 déjà utilisé

Apache occupait le port 80 de l'hôte. GLPI est publié sur le port 8080, sans toucher au service existant.

### Docker Desktop instable avec VirtualBox

Le moteur de Docker Desktop se dégradait dès le démarrage de la VM Windows Server. Docker Desktop fait tourner sa propre VM sous KVM : deux hyperviseurs se partageaient donc le processeur et la mémoire. La migration vers Docker Engine, qui n'utilise pas d'hyperviseur, a résolu le problème, sans perte de données.

![Architecture avant et après la migration](docs/images/migration-docker-engine.png)

### LDAP refusé par Windows Server 2025

Le contrôleur de domaine refuse un *bind* simple non chiffré sur le port 389 :

![Erreur Strong(er) authentication required](docs/images/ldap-refuse.png)

Plutôt que de désactiver cette protection, une autorité de certification a été mise en place pour passer en LDAPS, avec vérification stricte du certificat :

![Certificat vérifié, code retour 0](docs/images/ldaps-verifie.png)

## Sauvegarde et restauration

**Sauvegarder** la base et le volume de GLPI :

```bash
mkdir -p sauvegardes
docker compose exec db sh -c 'mysqldump -uglpi -p"$MYSQL_PASSWORD" \
    --single-transaction --no-tablespaces --set-gtid-purged=OFF glpi' > sauvegardes/glpi_dump.sql
docker run --rm -v glpi_glpi_data:/data -v "$PWD/sauvegardes":/backup alpine \
    tar czf /backup/glpi_data.tgz -C /data .
```

**Restaurer** sur une installation vierge. La base doit être importée avant le démarrage de GLPI, sinon il lance une installation neuve. Attendre que MySQL affiche `ready for connections` avant l'import :

```bash
docker compose up -d db
docker compose logs db | tail -3
docker compose exec -T db sh -c 'mysql -uglpi -p"$MYSQL_PASSWORD" glpi' < sauvegardes/glpi_dump.sql
docker run --rm -v glpi_glpi_data:/data -v "$PWD/sauvegardes":/backup alpine \
    tar xzf /backup/glpi_data.tgz -C /data
docker compose up -d
```

> **Ne publiez jamais ces fichiers.** Le dump contient les hashs des mots de passe, et l'archive contient `glpicrypt.key`, la clé qui déchiffre les secrets de GLPI. Le `.gitignore` les exclut, ainsi que `.env`.

## Limites et perspectives

Ce dépôt décrit un laboratoire, pas une installation prête pour la production :

- GLPI est servi en HTTP sur le port 8080, ouvert sur le réseau local. Les ports publiés par Docker contournent `ufw`.
- Les notifications par courriel et la synchronisation automatique avec l'annuaire ne sont pas configurées.
- L'inventaire est saisi à la main.

Prochaines étapes, non réalisées à ce jour :

- [ ] Inventaire automatique avec GLPI Agent
- [ ] Accès distant par VPN (WireGuard ou Tailscale)
- [ ] Tests d'accès et de sécurité, HTTPS
