# Stage Explorer — Carte des entreprises pour le bac pro CIEL

Stage Explorer est une carte interactive destinée à aider les élèves du **bac pro CIEL (Cybersécurité, Informatique et réseaux, Électronique)** à identifier des structures susceptibles de les accueillir en PFMP.

Le projet couvre principalement les départements **06 (Alpes-Maritimes), 13 (Bouches-du-Rhône) et 83 (Var)**.

[**Ouvrir Stage Explorer**](https://travis4899.github.io/bacpro-ciel-lorgues-pfmp/)

## Origine et sélection des données

Les données d'entreprises proviennent de **[data.gouv.fr](https://www.data.gouv.fr/)** et des jeux de données publics associés, notamment les données du répertoire Sirene. Elles sont complétées par d'autres sources ouvertes (OpenStreetMap, annuaire de l'administration) et, lorsque cela est possible, par les coordonnées publiées par les entreprises.

Les établissements sont sélectionnés et classés à partir de leurs **codes NAF** et d'autres critères de qualification. Les activités NAF sont rapprochées du **référentiel du diplôme BAC PRO CIEL** : systèmes d'information, réseaux et télécommunications, cybersécurité, électronique et activités connexes. Ce rapprochement permet d'estimer la pertinence d'une structure pour une PFMP ; il constitue une aide à la recherche, pas une garantie qu'elle accueille des stagiaires.

Les données sont ensuite géolocalisées, dédoublonnées et enrichies. Les informations disponibles peuvent être incomplètes ou ne plus être à jour : elles doivent être vérifiées avant toute prise de contact.

## Fonctionnalités

- Carte et liste des entreprises, avec recherche par nom, commune, activité ou code NAF.
- Filtres par pertinence CIEL, famille de métiers, pôle du référentiel, département, distance et moyens de contact.
- Fiches avec coordonnées et contacts lorsqu'ils sont disponibles.
- Favoris enregistrés dans le navigateur.
- Suivi des structures ayant déjà accueilli un élève.
- Interface d'administration réservée aux enseignants autorisés : modification des fiches, statut « Stage réalisé » et masquage.
- Consultation publique en lecture seule.

## Architecture

| Composant | Rôle |
|---|---|
| **GitHub Pages** | Héberge le site statique (HTML, CSS et JavaScript). |
| **Supabase / PostgreSQL** | Base centrale de référence ; le site y lit directement les fiches publiables. |
| **Supabase Auth** | Authentification individuelle des enseignants. |
| **SQLite** (database/entreprises.db) | Copie locale de travail utilisée par les scripts de collecte, de traitement et de synchronisation. |
| **Scripts Python** | Collecte, dédoublonnage, qualification CIEL, géocodage et synchronisation. |
| **Umami Cloud** | Mesure d'audience du site. |

Le site est statique : aucune collecte ni aucun traitement Python ne s'exécute sur GitHub Pages. Les fiches affichées sont lues dans Supabase ; les exports JSON/CSV du dépôt sont conservés comme sauvegardes et ressources secondaires.

## Base de données Supabase

Supabase est la **source centrale des fiches**. La copie SQLite permet de travailler localement et de lancer les traitements ; elle est synchronisée avec la base centrale.

### Principales tables et vues

| Objet | Fonction |
|---|---|
| public.entreprises | Table principale des établissements (clé primaire : siret). Contient identité, adresse, code NAF, catégorie, coordonnées, contacts, classement CIEL, suivi de stage et état de publication. |
| public.meta | Métadonnées du référentiel. |
| private.enseignants | Liste des comptes autorisés à administrer les fiches ; cette table n'est pas exposée à l'API publique. |
| public.lieux_publics | Vue de lecture utilisée par le site ; elle ne présente que les champs et fiches destinés à la consultation publique. |

Dans entreprises, les champs adeq, poles, acts et fam décrivent le rapprochement avec les activités et pôles CIEL. stage conserve l'information de stage réalisé, masquer contrôle la publication, overrides mémorise les corrections manuelles à préserver et revision permet de détecter les modifications concurrentes.

### Accès et sécurité

- Les visiteurs utilisent une clé **publishable** prévue pour le navigateur et consultent uniquement les données autorisées par la vue et les règles RLS.
- Les enseignants se connectent avec leur compte Supabase Auth. Les droits d'écriture sont réservés aux comptes inscrits dans la liste blanche privée ; les contrôles sont appliqués côté base, pas seulement dans l'interface.
- Les modifications réalisées depuis le site sont enregistrées directement dans Supabase. Elles sont ajoutées aux overrides afin de ne pas être écrasées par les prochaines mises à jour automatiques.
- Les scripts locaux utilisent une clé secrète serveur (SUPABASE_SERVICE_ROLE_KEY ou SUPABASE_SECRET_KEY). **Cette clé ne doit jamais être placée dans le site, dans un fichier versionné ou dans le dépôt public.**

### Synchronisation avec SQLite

La synchronisation repose sur un instantané local du dernier état échangé et compare cet état avec SQLite et Supabase :

- une modification présente d'un seul côté est propagée ;
- des modifications sur des champs différents peuvent être fusionnées ;
- une correction protégée par overrides est préservée ;
- des modifications concurrentes incompatibles sont signalées au lieu d'être écrasées automatiquement.

Les tables locales sync_state et sync_meta conservent ces instantanés, révisions et marqueurs. Elles sont indispensables au mécanisme de synchronisation et doivent être conservées avec la base SQLite.

## Administration des fiches

La gestion pédagogique des fiches se fait **directement depuis le site**, après connexion avec un compte enseignant autorisé.

L'enseignant peut modifier les informations d'une fiche (nom, adresse, contacts et note), indiquer qu'un stage a été réalisé, ou masquer/rétablir une fiche. Les changements sont enregistrés dans Supabase et deviennent visibles sur le site sans export ni publication GitHub.

Les visiteurs non connectés ne disposent que de la consultation. La création des comptes enseignants et l'attribution des droits sont réservées à l'administrateur du projet.

## Installation et configuration du poste de travail

Prérequis : Linux, Git et Python 3.10 ou supérieur.

```bash
git clone https://github.com/travis4899/bacpro-ciel-lorgues-pfmp.git
cd bacpro-ciel-lorgues-pfmp
```

Créer un fichier .env à la racine du dépôt :

```dotenv
SUPABASE_URL=https://VOTRE-PROJET.supabase.co
SUPABASE_SERVICE_ROLE_KEY=VOTRE_CLE_SECRETE
```

Récupérer l'URL du projet et la clé secrète dans les paramètres Supabase. Ces informations doivent rester dans le fichier .env local et ne jamais être publiées sur GitHub. Le fichier .env est ignoré par Git. Les variables déjà présentes dans l'environnement du terminal restent prioritaires.

Pour initialiser un poste à partir des données centrales :

```bash
sh ./stage-explorer.sh --init-poste
```

Cette opération sauvegarde une éventuelle base SQLite existante puis récupère les fiches et l'état de synchronisation depuis Supabase. Elle ne modifie pas la base distante.

## Mise à jour et maintenance

Le point d'entrée recommandé est stage-explorer.sh :

| Commande | Utilisation |
|---|---|
| sh ./stage-explorer.sh --sync | Synchronisation seule entre SQLite et Supabase. |
| sh ./stage-explorer.sh --maj | Mise à jour complète : synchronisation, collecte (cache réutilisé), construction, intégration SQLite, nouvelle synchronisation et exports. |
| sh ./stage-explorer.sh --maj-api | Même chaîne, avec rafraîchissement des caches API concernés. |
| sh ./stage-explorer.sh --init-poste | Initialise une copie locale depuis Supabase. |
| sh ./stage-explorer.sh --init-base | Première création de la base centrale uniquement ; confirmation explicite demandée. |

Après une mise à jour, vérifier le bilan de synchronisation. En cas de conflit, ne pas forcer l'écrasement : examiner les champs concernés et sauvegarder la base SQLite avant toute opération corrective.

Documentation complémentaire :

- [Documentation des scripts](scripts/README.md) — rôle des scripts, options et configuration.
- [Maintenance](docs/MAINTENANCE.md) — procédures, sauvegardes et résolution des incidents.
- [Architecture Supabase](docs/architecture-supabase.md) — détails du modèle, des accès et de la synchronisation.
- [Administration des enseignants](docs/administration.md) — comptes et droits.

## Publication et services

- **Site :** [GitHub Pages](https://travis4899.github.io/bacpro-ciel-lorgues-pfmp/)
- **Code source :** [GitHub](https://github.com/travis4899/bacpro-ciel-lorgues-pfmp)
- **Base centrale et authentification :** [Supabase](https://supabase.com/)
- **Statistiques de fréquentation :** [Umami Cloud](https://cloud.umami.is/)

Un push sur main déclenche la publication du site par GitHub Actions. Le workflow publie les fichiers statiques ; il ne lance ni collecte, ni traitement, ni synchronisation de la base.

## Données, confidentialité et licences

Le dépôt étant public, les fichiers versionnés (dont les exports et la base SQLite lorsqu'elle est présente) ainsi que leur historique Git sont accessibles publiquement. N'y conserver que des informations professionnelles destinées à être diffusées. Les secrets Supabase restent exclusivement dans l'environnement local.

Le site utilise Umami Cloud pour mesurer sa fréquentation. Les modalités d'information des visiteurs et les obligations applicables en matière de protection des données doivent être vérifiées pour le contexte de l'établissement.

Stage Explorer est une adaptation du projet [Trouve Ta Voie PFMP](https://forge.apps.education.fr/bacprociel/lp-louise-michel-ruffec/Trouve_Ta_Voie_PFMP), développé au lycée Louise Michel de Ruffec. Le code est distribué sous licence MIT ; les licences des sources de données et bibliothèques utilisées sont indiquées dans l'interface et les fichiers du projet.
