# Rôles & contributions

Gaïa distingue deux niveaux d'utilisateurs connectés, plus le visiteur anonyme. Chaque niveau donne un pouvoir différent sur les données et les débats — et un compte peut cumuler plusieurs responsabilités de représentant.

Cette page explique les permissions. Les circuits de publication sont détaillés dans [Contribution](#/contribution).

## Les niveaux d'accès

| Rôle | Comment on l'obtient | Ce qu'il peut faire |
|---|---|---|
| **Visiteur** | Aucun compte requis | Explorer les cartes et lire les débats publics. |
| **Utilisateur** | Création de compte et profil | Ouvrir un débat sur une donnée. Il peut écrire dans les débats qu'il a créés ou auxquels il a été invité. |
| **Représentant** *(responsable de fractale)* | Nommé par l'admin ou par le représentant au-dessus | Envoyer son rapport annuel (CSV) et publier des overwrites sur ses territoires gérés et suivis ; décider des débats de son périmètre ; renommer ses territoires gérés ; écrire aux représentants sous lui ; retirer un représentant sous lui. |
| **Admin Gaïa** | Promotion manuelle en base | Seul à utiliser l'onglet **Contribuer** (import CSV direct) ; nomme les représentants, rejette les overwrites, modère les débats, gère les seuils et limites mondiaux, pilote le redécoupage territorial. |

## Le périmètre d'un représentant : fractale exacte, plus les territoires suivis

> [!note] Depuis l'import CSV représentant (spec 019), le périmètre suit la **fractale exacte
> attribuée** — il ne s'étend plus automatiquement aux descendants. C'est un changement par rapport à
> l'ancien comportement par préfixe.

- Être attribué sur `1.2.2` donne le droit d'agir sur `1.2.2`, et seulement `1.2.2` — pas sur `1.2.2.1`
  ni sur ses autres descendants, sauf attribution séparée pour chacun.
- Un compte peut détenir **plusieurs** attributions exactes en même temps : par exemple `1.2.2` et
  `1.2.5`, sans lien de parenté entre elles.
- Une action sur une fractale non attribuée est refusée, même si elle est géographiquement incluse dans
  une fractale détenue, **sauf** si elle est suivie en l'absence de collège (voir ci-dessous).
- Une chaîne part d'un territoire (son sommet) et descend un niveau à la fois ; chaque niveau tenu est
  une attribution exacte (voir « Nomination des représentants » ci-dessous).

### Territoires suivis en l'absence de collège

Un territoire **sans représentant** est **suivi** par le représentant le plus proche au-dessus de lui.
Sur un territoire suivi, ce représentant décide vital, limite et valeurs des empreintes (overwrite,
import CSV) et tranche les débats. Le Mot du Collège et le renommage restent réservés aux territoires
gérés. Dès qu'un représentant est nommé sur un territoire suivi, il quitte la liste et le droit tombe ;
les valeurs déjà saisies restent en vigueur. La liste est calculée, jamais enregistrée.

### Renommer un territoire

Un représentant peut renommer chacun de ses territoires gérés (Espace Représentant, onglet
« Mes territoires », fiche du territoire). Le nouveau nom s'affiche pour tous, partout ; « Revenir au nom
officiel » l'annule.

Le **rapport annuel** (Espace Représentant) couvre les territoires gérés et suivis du représentant.
Dans **Explorer**, le bouton de modification directe suit la même règle. Un admin peut publier un
overwrite direct sur tout territoire, et l'onglet **Contribuer** (import CSV direct) lui est réservé.

> [!note] L'**héritage** existe encore, mais seulement en **lecture** pour les seuils vitaux et les
> limites : un descendant sans valeur propre utilise celle du parent le plus proche qui en a une. Cela
> ne donne aucun droit d'édition — voir [KGI & Indicateurs](#/kgi-et-indicateurs).

## Rapport annuel et modifications en direct

Un représentant publie de deux façons, détaillées dans [Contribution](#/contribution) :

- **Rapport annuel** (onglet « Rapport annuel ») : exporte un fichier, l'édite hors-ligne, puis
  l'envoie pendant la fenêtre d'envoi (1er novembre – 25 décembre, heure de Paris). Seul le dernier
  envoi compte ; il est publié le 26 décembre. Le représentant du dessus lit les envois de ses
  sous-représentants.
- **Overwrite** : corrige une seule valeur depuis la fiche du territoire dans **Explorer**, avec effet
  immédiat.

L'onglet **Dernières modifications** liste les overwrites du périmètre, avec un bouton « Voir vital et
limite » qui ouvre l'onglet Vitals et Limites sur le bon territoire et la bonne empreinte. Les
modifications de plus de 2 ans sont effacées automatiquement, sauf la dernière valeur de chaque case
(territoire × indicateur × année), qui reste en vigueur.

Il n'existe plus de file de validation admin pour les contributions : l'admin ne relit plus les valeurs
avant publication. Il conserve un contrôle *a posteriori* sur les overwrites (il peut les rejeter) et
sur les débats (modération, nullification).

Les anciennes lignes `contributions` — issues de l'ancien circuit d'observation avec validation admin —
restent lues par l'application pour préserver l'historique, mais aucune nouvelle contribution de ce type
ne peut plus être créée.

Toutes les modifications restent dans l'historique avec leur auteur, leur source, l'ancienne valeur et
la nouvelle valeur.

## Débats citoyens

```text
[Utilisateur connecté]
     │ ouvre un débat sur une donnée
     ▼
[Débat public]  ← visible immédiatement
     │
     ├── discussion et preuves
     ├── signalement éventuel
     └── résolution ou rejet administratif
```

1. Tout utilisateur connecté avec un profil peut ouvrir un débat depuis **Explorer**.
2. Le débat est visible dès sa création. La modération intervient donc après publication.
3. Le créateur, le représentant territorial, les admins et les participants invités peuvent écrire.
4. Un admin peut nullifier un débat sans modification de valeur.
5. Le représentant territorial décide **Oui** ou **Non**. **Oui** renvoie vers l'overwrite prérempli ; **Non** clôt le débat sans modification.
6. Après un **Non**, le créateur peut se dire satisfait ou demander une escalade admin.

## Nomination des représentants

1. Un représentant nomme une personne sans territoire sur **n'importe quel territoire libre sous lui**
   (Espace Représentant, onglet « Mes territoires » : ouvrir la fiche d'un territoire suivi, puis
   « Nommer un représentant »).
   L'admin fait de même depuis **Espace Admin › Constructeur de chaîne**, à partir de la planète.
2. Ce territoire devient le **sommet** de la chaîne de la personne nommée.
3. La personne nommée **descend elle-même** sa chaîne, un sous-territoire direct à la fois, jusqu'à un
   quartier (niveau 8). Un encadré « Votre chaîne s'arrête à … » le lui rappelle.
4. Une chaîne qui n'atteint pas un quartier est permise, mais signalée à l'admin dans
   « Représentants sans quartier » : chaîne arrêtée en route, ou aucun quartier sous le territoire.
5. Un retrait se fait du **bas vers le haut** ; « Retirer » côté représentant enlève toute la chaîne
   de la personne. Il passe par un formulaire : **territoire qui décide** (obligatoire, un territoire
   au-dessus de la personne et dans la zone de celui qui retire), **date de la décision du collège**
   (aujourd'hui par défaut, jamais dans le futur) et **motif** facultatif. La décision est enregistrée
   (lisible par l'admin, l'auteur du retrait et la personne retirée).
6. La personne retirée est prévenue : un bandeau s'affiche à sa prochaine connexion (collège, date,
   motif), et la messagerie de celui qui retire s'ouvre avec un e-mail prêt à envoyer.

## Page « Mes territoires »

**Comparaison temporaire** : un interrupteur « Ancienne vue / Nouvelle vue » dans l'en-tête de l'Espace
Représentant (ancienne par défaut ; lien direct `?vue=nouvelle` ou `?vue=ancienne`, choix retenu dans le
navigateur). L'ancienne vue garde les onglets « Territoires gérés et suivis » et « Attribuer un
sous-territoire ». Les deux vues font la même chose.

Dans la nouvelle vue, une seule page réunit les territoires gérés, suivis et ceux tenus par d'autres en dessous :

- **En haut** : les représentants que l'on a nommés soi-même (les « directs »), avec le nombre de
  représentants sous chacun et les chaînes incomplètes. Les autres, nommés plus bas, n'y figurent pas.
- **À gauche** : un seul arbre, qui part des territoires gérés, et une seule recherche (territoire ou
  nom de personne de sa zone), qui affiche une liste de résultats.
- **À droite** : la fiche du territoire cliqué, avec ses actions : renommer et vitals et limites
  (géré), nommer un représentant et vitals et limites (suivi), retirer (tenu par un autre, n'importe
  où dans sa zone).

## Écrire aux représentants de sa zone

Dans « Mes territoires », un représentant coche des territoires sous lui. Cocher un
territoire coche tout son sous-arbre ; on peut ensuite décocher une branche. Le bouton ouvre la
messagerie avec, en copie cachée, les adresses de tous les représentants des territoires cochés. Un
représentant voit donc les adresses des représentants placés sous lui — et seulement eux.

Les imports CSV et overwrites déjà publiés restent dans l'historique après une révocation.

## Cas particuliers

« **Un représentant peut-il publier directement ?** » Oui, de deux façons : un overwrite pour une
valeur isolée, ou un import CSV pour plusieurs cellules d'un coup. Aucune des deux n'attend de
validation admin.

« **Un utilisateur normal peut-il proposer une donnée ?** » Il ne peut pas l'appliquer directement. Il
peut proposer une valeur et joindre des preuves dans un débat.

« **Être représentant d'un territoire rend-il automatiquement représentant de ses sous-territoires ?**
» Non, depuis spec 019. Chaque fractale doit être attribuée explicitement — voir la note ci-dessus sur
le périmètre exact.

« **Qui modère un débat sur un territoire sans représentant ?** » L'admin peut le signaler, le rejeter ou le résoudre.

« **Le statut représentant est-il un rôle de profil ?** » Non. Il est dérivé des attributions
enregistrées dans `fractal_responsibilities`. Un compte est représentant dès qu'au moins une fractale
lui est attribuée.
