Ajout des icônes d'installation — VisitePRO

Origine des icônes
  icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png
  et favicon-32.png sont générés à partir de l'image fournie par l'utilisateur
  (VisitePRO.jpg, capture d'écran de l'application) :
      - redimensionnement haute qualité (LANCZOS) vers la taille demandée,
      - conversion au format PNG (sans perte),
      - aucune modification du contenu : l'image est utilisée telle quelle,
        sur fond transparent pour les bords (image déjà carrée 2048 × 2048).
  Le fichier VisitePRO.jpg livré à côté est la même capture, compressée
  (512 × 512, ~26 Ko), pour référence visuelle.

Tailles fournies
  icon-192.png              192 × 192  — exigée par Chrome pour proposer l'installation
  icon-512.png              512 × 512  — écrans haute résolution
  icon-maskable-512.png     512 × 512  — variante « maskable » (recadrage d'écran d'accueil)
  apple-touch-icon.png      180 × 180  — écran d'accueil iOS
  favicon-32.png            32 × 32    — onglet de navigateur

Fichier de référence
  logo-visitepro.png        logo de l'application isolé sur fond blanc (512 × 512),
                            extrait de l'image jointe ; document de référence.

Procédure GitHub
  1. github.com/eungwepe-byte/VisitePRO → Add file → Upload files
  2. glisser les fichiers ci-dessus à la racine (ils remplacent les versions
     précédentes portant le même nom)
  3. Commit changes → le workflow Pages redéploie automatiquement

Vérification attendue (après déploiement)
  /icon-192.png, /icon-512.png, /icon-maskable-512.png,
  /apple-touch-icon.png, /favicon-32.png → 200
  /manifest.webmanifest → 200
