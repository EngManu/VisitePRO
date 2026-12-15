Ajout des icônes d'installation et du logo — VisitePRO

Fichiers à déposer à la RACINE du dépôt (et non dans un sous-dossier) :
  icon-192.png            icône 192 × 192 (exigée par Chrome pour proposer l'installation)
  icon-512.png            icône 512 × 512
  icon-maskable-512.png   variante « maskable » (recadrage d'écran d'accueil)
  apple-touch-icon.png    180 × 180 (écran d'accueil iOS)
  favicon-32.png          favicon de secours
  manifest.webmanifest    manifeste : ses icônes pointent vers ./icon-*.png

Fichiers de référence (non utilisés par le manifeste) :
  logo-visitepro.png      le logo de l'application isolé sur fond blanc, 512 × 512
                          (extrait de l'image VisitePRO.jpg jointe)
  VisitePRO.jpg           version compressée de la capture d'écran fournie
                          (512 × 512, ~26 Ko) ; référence visuelle, pas utilisée
                          comme icône. La version originale (2048 × 2048,
                          1,4 Mo) reste disponible dans le fil.

Procédure GitHub
  1. github.com/eungwepe-byte/VisitePRO → Add file → Upload files
  2. glisser les fichiers ci-dessus (ils se placent à la racine)
  3. Commit changes → le workflow Pages redéploie automatiquement

Vérification attendue :
  /icon-192.png, /icon-512.png, /icon-maskable-512.png, /apple-touch-icon.png → 200
  /manifest.webmanifest → 200

Installation sur téléphone (après déploiement) :
  Android Chrome : menu ⋮ → « Installer » (ou « Ajouter à l'écran d'accueil »)
  iPhone/iPad Safari : Partager → « Ajouter à l'écran d'accueil »
