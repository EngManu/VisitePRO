# VisitePRO

Application web de terrain pour réaliser, compléter et exporter un **rapport d'inspection**.
Fonctionne entièrement dans le navigateur : aucune installation serveur, aucun compte, aucune
base de données distante.

## Fonctionnalités

- **Projet** : données d'entreprise, référent, type d'inspection, nombre de version.
- **Zones** : découpage du site en zones de travail.
- **Lots / points d'inspection** : libellés, réponses, relevés, photos et schémas.
- **Observations** : notes, sévérité, photos, actions recommandées.
- **Signatures** : tracé libre (doigt ou souris) sur les blocs de signature.
- **Rapport** : mise en page imprimable du projet, des zones, des lots, des observations et des signatures.

## Exports

| Action | Format | Comportement |
|---|---|---|
| **Exporter en PDF** | `.pdf` (A4) | jsPDF intégré, sans dépendance réseau. |
| **Exporter en Word** | `.doc` | Fichier DOC au format MS Word (style de rapport reproduit). |
| **Exporter le JSON** | `.json` | Sauvegarde complète du projet (reimport possible). |
| **Imprimer** | — | Impression navigateur de la fiche prête, sans chrome ni boutons. |

### « Enregistrer sous »

Les boutons d'export ouvrent une boîte de dialogue **« Enregistrer sous »** : le nom du fichier
est prérempli (`Rapport_Inspection_<projet>_V<version>_<date>.pdf`, `.doc`, `.json`).

- Si le navigateur expose l'API `showSaveFilePicker` (Chrome/Edge récents), le fichier est écrit
  au chemin choisi.
- Sinon (ou si l'écriture échoue), l'export retombe automatiquement sur un téléchargement
  classique.
- En cas d'annulation de la boîte de dialogue, rien n'est produit ni téléchargé.

> L'export dépend de l'API du navigateur : un navigateur très ancien peut limiter l'API de
> sauvegarde, le repli téléchargement reste alors actif.

## Données et confidentialité

- Données du projet : `localStorage` (clé `visitePro2_data`).
- Photos : `IndexedDB` (base `VisitePRO_WebApp_DB`).
- Aucune donnée n'est envoyée à un serveur. Le fichier s'utilise donc en mode déconnecté.
- Le bouton « Enregistré » indique l'enregistrement local automatique ; il ne signifie pas qu'un
  fichier a été téléchargé.

## Télécharger l'application

Le bouton **« ⬇ Télécharger l'application (fichier HTML autonome) »** dans le panneau
*Paramètres* recopie le fichier servi (`index.html`) en local : l'application peut alors être
ouverte directement depuis l'appareil, sans serveur. Ce bouton n'est pas disponible en
ouverture locale (`file://`) : dans ce cas, récupérez `index.html` depuis le dépôt.

## Application installable et hors ligne

Le fichier `sw.js` (service worker) met l'écran en cache : l'application s'ouvre instantanément et
reste consultable sans connexion après la première visite. Il ne s'enregistre qu'en `http(s)`
(GitHub Pages) ; une ouverture en local (`file://`) n'en a pas besoin, le fichier étant autonome.

Sur Android Chrome, l'invite **« Installer »** peut apparaître (icône + manifeste + service worker).
Sur iPhone/iPad, Safari n'offre pas d'installation automatique : utilisez **Partager → Ajouter à
l'écran d'accueil**.



1. Ouvrir `index.html` dans un navigateur récent (Chrome, Edge, Firefox, Safari).
2. Cliquer sur « Démarrer » puis cocher l'avertissement de sécurité.
3. Renseigner le projet, puis compléter l'inspection.

L'application peut aussi être servie depuis un serveur statique (voir plus bas) : les boutons
d'export et la sauvegarde locale se comportent alors de manière identique.

## Installer sur mobile / bureau

Le fichier `manifest.webmanifest` et les icônes livrées à la racine du dépôt permettent l'installation
(icône d'application, écran d'accueil, affichage plein écran) lorsque l'application est servie
en HTTPS :

- Chrome / Edge : menu « ⋮ » → **Installer VisitePRO**.
- iOS Safari : « Partager » → **Ajouter à l'écran d'accueil**.
- Android : « Ajouter à l'écran d'accueil ».

Le favicon et le logo de démarrage sont également intégrés directement dans `index.html`
(data URI) : ils restent donc valables lorsque le fichier est ouvert en local.

## Structure du dépôt

```
.
├── index.html              # application complète (HTML/CSS/JS, jsPDF 2.5.1 intégré)
├── manifest.webmanifest    # métadonnées d'installation (nom, couleurs, icônes)
├── icon-192.png            # icône 192 × 192, générée depuis la capture fournie
│                            # (l'application utilise l'image comme icône d'installation)
├── icon-512.png            # icône 512 × 512 (écrans haute résolution)
├── icon-maskable-512.png   # variante « maskable » (recadrage sécurisé par les OS)
├── apple-touch-icon.png    # 180 × 180 (écran d'accueil iOS)
└── favicon-32.png          # favicon de secours
├── README.md
├── ATTRIBUTION.md
└── .gitignore
```

## Déploiement (GitHub Pages)

1. Déposer le contenu du dossier sur la branche `main` (racine du dépôt).
2. Dans *Settings → Pages*, choisir **Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. L'application est disponible à l'adresse `https://<compte>.github.io/<dépôt>/`.

L'adresse `start_url: "."` du manifeste fonctionne alors correctement.

## Stack

- HTML / CSS / JavaScript vanilla (aucune dépendance externe).
- jsPDF **2.5.1** (MIT) intégré en local pour l'export PDF — fonctionne sans connexion.
- Aucun appel réseau : tout est calculé dans le navigateur.

## Licences et attributions

Voir [ATTRIBUTION.md](ATTRIBUTION.md).
