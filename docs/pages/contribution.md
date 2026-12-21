# Contribuer aux données

Contribuer, ce n'est pas ressaisir une valeur à la main. Gaïa sépare la modification rapide, l'import en masse et la discussion publique.

Le mécanisme disponible dépend du rôle de la personne connectée.

## Vue d'ensemble

| Mécanisme | Qui peut l'utiliser ? | Effet sur la donnée | Contrôle |
|---|---|---|---|
| **Rapport annuel** | Représentant, sur ses territoires gérés et suivis | Publie le dernier envoi le 26 décembre | Fenêtre d'envoi 1er nov. – 25 déc. contrôlée par le serveur |
| **Import / export CSV direct** | Admin seulement (onglet Contribuer) | Publie plusieurs cellules d'un coup, dès validation du fichier | Validation stricte à l'import |
| **Modification en direct** (*overwrite*) | Représentant sur son périmètre, ou admin | Remplace immédiatement la valeur affichée pour une cellule | Rejet possible après publication par un admin |
| **Débat sur une donnée** | Tout utilisateur connecté avec un profil | Aucun changement automatique | Signalement et modération après publication |

Un visiteur sans compte peut consulter les données et les débats publics. Il ne peut pas publier.

> [!note] Depuis décembre 2026, l'onglet **Contribuer** est réservé à l'admin. Les représentants
> passent par l'onglet **Rapport annuel** de leur Espace Représentant (voir section 0).

## 0. Rapport annuel (représentant)

Calendrier, heure de Paris :

| Période | Ce qui est possible |
|---|---|
| 15 – 31 octobre | Consulter et exporter son fichier |
| 1er novembre – 25 décembre | Exporter, importer, **envoyer** ; chaque envoi remplace le précédent |
| 26 décembre 00:00 | Publication du dernier envoi de chaque représentant |
| 26 – 30 décembre | Lecture seule |
| Reste de l'année | Onglet fermé |

Le fichier reprend le format CSV décrit ci-dessous (sans colonnes vital/limite, gérées dans l'onglet
Vitals et Limites). Un envoi hors fenêtre est refusé par la base, pas seulement par l'écran. Tant qu'il
n'est pas publié, un envoi n'est lisible que par son auteur, le représentant du dessus et l'admin.

## Prérequis

Il faut d'abord créer un compte et compléter son profil public. Le profil peut représenter un citoyen, une association, une entreprise, une collectivité ou un organisme de recherche.

La saisie de données reste réservée aux représentants et aux admins. Un admin nomme les représentants et définit leur périmètre dans la [Hiérarchie fractale](#/hierarchie-fractale).

## 1. Import / export CSV (format, et import direct admin)

C'est le mécanisme principal pour publier plusieurs valeurs à la fois. Un représentant qui gère plusieurs fractales n'édite pas cellule par cellule dans l'app : il exporte un tableau, le corrige hors-ligne, puis le réimporte en une seule publication.

```text
[Représentant]
     │ Exporter CSV
     ▼
Fichier large : une ligne par fractale × année,
source / URL / justification de la ligne + colonnes data / vital / limite
+ source / URL / justification par cellule (facultatives)
     │ édition hors-ligne (tableur)
     ▼
Importer un CSV modifié
     │ validation stricte du fichier entier
     ├── une seule cellule invalide ──► rejet total, rien n'est publié
     └── fichier valide ──► aperçu : cellules changées / inchangées / vides ignorées
                                   │ confirmation
                                   ▼
                        publish_representative_import
                        (publication atomique)
```

**Exporter.** Depuis l'onglet **Contribuer**, le bouton `Exporter CSV` télécharge un fichier couvrant
exactement les fractales attribuées au représentant — jamais leurs descendants ni leurs voisines. Le
fichier reste lisible dans un tableur : une ligne par fractale et par année, avec les valeurs de
données, les seuils vitaux et les limites de fractale déjà en place.

**Éditer.** Juste après l'année, trois colonnes valent pour toute la ligne : `source_label`,
`source_url` et `justification`. Chaque cellule modifiable (donnée, vital, limite) porte en plus ses
trois colonnes propres (`<colonne>.source_label`, etc.) : remplies, elles remplacent celles de la ligne
pour cette cellule ; vides, la source de la ligne s'applique. Exemple : une ligne sourcée « Enquête
habitants 2026 » dont seule la cellule énergie porte « Facture EDF 2025 ». Une cellule laissée vide dans le fichier
n'est **jamais** interprétée comme une suppression : elle est simplement ignorée à l'import.

**Importer.** Le bouton `Choisir un fichier` relit le CSV modifié et affiche un aperçu chiffré : lignes
lues, cellules modifiées, cellules inchangées, cellules vides ignorées. Toute cellule changée sans
source ou sans justification (ni dans sa colonne, ni dans celle de la ligne), toute ligne hors périmètre du représentant, toute année hors de
1900–2100 ou toute ligne dupliquée (même fractale, même année) bloque **tout** le fichier — la
publication reste tout ou rien.

**Publier.** Le bouton `Publier toutes les cellules` envoie le lot validé à
`publish_representative_import`, qui écrit toutes les cellules changées en une seule transaction. Rien
n'est publié tant qu'une erreur bloquante subsiste dans le fichier ; un rapport téléchargeable détaille
chaque ligne et chaque cellule rejetée.

> [!note] Un CSV importé publie une année arbitraire entre 1900 et 2100 — pas seulement les années
> système 1993 / 2023 / 2050. Cette année devient aussitôt disponible dans **Explorer**, sans étape de
> validation admin. Voir [Règles & variables](#/regles-et-variables).

**Rétro-compatibilité.** Les anciens fichiers CSV restent acceptés à l'import, qu'ils portent leurs
colonnes source / URL / justification seulement par ligne ou seulement par cellule.

Il n'existe plus de file de validation admin pour les contributions : publier un import valide suffit,
sans relecture centrale a posteriori.

## 2. Modifier immédiatement une donnée

Une modification en direct, appelée *overwrite* dans l'interface, sert à corriger rapidement une seule valeur déjà affichée, sans passer par un fichier.

Le représentant sélectionne un territoire dans **Explorer**, puis clique sur **Modifier en direct**. Il indique la nouvelle valeur et sa source. Une URL et une justification peuvent aussi être ajoutées.

La modification devient immédiatement active. Elle est enregistrée avec :

- l'ancienne valeur ;
- la nouvelle valeur ;
- le territoire, la métrique et l'année ;
- l'auteur et la date ;
- la source et la justification.

Le représentant ne peut agir que sur ses fractales exactes. Par exemple, le responsable de `1.2.2` peut modifier `1.2.2`, mais pas `1.2.2.1` s'il n'en est pas directement responsable — le périmètre ne s'étend qu'aux fractales explicitement attribuées, pas à toute la descendance.

L'admin peut ensuite rejeter la modification depuis son espace. Dans ce cas, Gaïa retire cet overwrite et réaffiche la dernière valeur encore valide.

## 3. Ouvrir un débat sur une donnée

Un utilisateur normal ne peut pas modifier directement les mesures territoriales. Il peut toutefois contester une valeur ou proposer une correction dans un débat public.

Depuis **Explorer**, il sélectionne un territoire et un besoin (Logement, Mobilité, Alimentation, Achats). À droite de la carte, sous le Mot du Collège, trois encarts montrent **Débats en cours**, **Nouveau débat** et **Débats résolus** pour ce territoire et ce besoin. Changer d'année ou d'empreinte ne change pas la liste ; changer de besoin, si.

Le bouton **Ouvrir un débat** ouvre le formulaire :

- un **motif** : « Je propose des modifications sur certains KPI, et/ou leur Vital et Limite » ou « Autre » ;
- pour le motif KPI, au moins une case parmi **Carbone**, **Énergie**, **Gaïa**, **Vital** et **Limite** ;
- un **objet** facultatif — sans objet, la première phrase du message sert de titre ;
- un message, qui devient le premier message du fil (préciser l'année concernée si besoin) ;
- jusqu'à cinq fichiers de 10 Mo chacun, aux formats PDF, PNG, JPG, WEBP, CSV et XLSX.

Chaque débat affiche ses cases cochées en étiquettes, puis son titre. Plusieurs débats peuvent être ouverts en même temps sur le même territoire et le même besoin. Les anciens débats, ouverts sur une donnée précise, gardent leurs étiquettes « empreinte · année ».

Le débat est visible immédiatement. Il n'attend pas une validation préalable.

### Qui peut écrire ?

L'écriture est réservée :

- au créateur du débat ;
- au représentant du territoire concerné ;
- aux admins ;
- aux participants ajoutés par un admin.

Les autres visiteurs peuvent lire le fil.

### Comment un débat se termine-t-il ?

Un admin peut nullifier le débat immédiatement. Le débat devient alors une archive en lecture seule, sans modification de valeur.

Pour un débat **KPI**, le représentant territorial tranche avec **Oui** ou **Non** :

- **Oui** : la correction est acceptée. Si une empreinte est cochée, Gaïa renvoie le représentant vers Explorer, avec le territoire et le besoin sélectionnés (et l'empreinte, si une seule est cochée), puis ouvre le formulaire d'overwrite ; l'année est celle choisie dans l'explorateur. Si seuls **Vital** et/ou **Limite** sont cochés, Gaïa ouvre l'onglet **Vitals et limites** de l'Espace Représentant sur ce territoire.
- **Non** : la proposition est rejetée. Le débat est clos sans modification de valeur.

Pour un débat **Autre**, le représentant écrit une réponse et clique **Clore avec une réponse** : la réponse s'ajoute au fil et le débat passe dans les débats résolus.

Si le créateur n'est pas satisfait d'un rejet, il peut demander une escalade admin depuis le débat. Gaïa enregistre cette escalade et tente d'envoyer un email à l'admin.

## Comment la valeur active est choisie

Gaïa commence par charger la donnée de base décrite dans les [Sources de données](#/sources-de-donnees). Le système superpose ensuite les imports CSV publiés, les overwrites encore actifs, et les anciennes contributions historiques conservées pour compatibilité.

Les changements sont appliqués par ordre chronologique. Pour une même fractale, année et cellule, la publication la plus récente prend donc le dessus — que la publication vienne d'un import CSV ou d'un overwrite direct.

```text
Donnée de base
      ▼
Imports CSV publiés + overwrites actifs (+ anciennes contributions historiques)
      │ tri chronologique, dernière publication gagne
      ▼
Valeur affichée dans les cartes et graphiques
```

La fiche du territoire affiche la source et le nom de l'auteur de la valeur active. Un import CSV ou un overwrite est signalé comme une modification effectuée par un représentant.

## Sécurité et périmètre

Les permissions sont vérifiées deux fois. L'interface masque les actions interdites, puis les règles de sécurité Supabase contrôlent à nouveau chaque écriture — y compris `publish_representative_import`, qui refuse toute cellule hors des fractales exactement attribuées à l'appelant.

Le périmètre d'un représentant ne suit plus l'héritage par préfixe pour l'import CSV : seule la fractale explicitement attribuée est exportable et importable, pas ses descendants. L'overwrite direct suit la même règle de périmètre exact.

Cette double vérification empêche un utilisateur de contourner l'interface en appelant directement l'API.

## À retenir

« **Je vois une erreur, mais je ne suis pas représentant.** » Ouvre un débat et joins tes sources. Le représentant du territoire pourra ensuite corriger la valeur.

« **J'ai plusieurs valeurs à corriger d'un coup.** » Exporte le CSV, corrige-le hors-ligne avec tes sources, puis importe-le. La publication de toutes les cellules est atomique.

« **Une seule valeur, correction urgente.** » Utilise un overwrite. La publication est immédiate, mais l'admin conserve un droit de retrait.

« **La résolution d'un débat annonce une correction.** » Cela ne suffit pas à changer les graphiques. Un import CSV ou un overwrite doit encore être publié.

Les pouvoirs de chaque acteur sont détaillés dans [Rôles & contributions](#/roles-et-contributions).
