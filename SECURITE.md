# Sécurité — VisitePRO

## 1. Architecture et périmètre

VisitePRO est un fichier HTML autonome (aucune bibliothèque externe, jsPDF intégré).
Il ne contient **aucune requête réseau sortante** : à l'ouverture, le navigateur ne contacte
que l'origine qui sert le fichier. Les données ne quittent jamais l'appareil.

Actifs protégés :
- le contenu des visites (noms de collaborateurs, entreprises, réserves, commentaires),
- les photos de chantier (pièces jointes),
- les signatures graphiques.

## 2. Menaces et mesures en place

| Menace | Mesure |
|---|---|
| Injection HTML / XSS via un nom de projet, une observation ou un import | Échappement systématique (`esc()`) de toute donnée utilisateur avant insertion DOM ; aucune valeur utilisateur n'est évaluée |
| Contenu malveillant importé (fichier JSON) | Import **validé** : taille maximale 5 Mo, structure contrôlée, champs de type texte plafonnés, logos acceptés uniquement en `data:image/…` (URL distantes refusées), nombres de zones/lots/intervenants bornés |
| Script injecté via un fichier importé | Le JSON importé n'est jamais exécuté ; il est relu via une liste de champs autorisées |
| Appel réseau inattendu / fuite vers un serveur | CSP : `default-src 'none'`, `connect-src 'self'` (téléchargement du fichier), `worker-src 'self'` (service worker), `object-src 'none'`, `base-uri 'none'`, `form-action 'none'` ; aucune bibliothèque distante |
| Image distante exfiltrant des données (logo importé) | Après import, un logo doit provenir de `data:image/…` ; une URL `http(s)` est ignorée et le logo par défaut conservé |
| Saturation du stockage local | Écritures `localStorage` en `try/catch` avec message d'erreur ; suppression des photos orphelines |
| Fichier modifié entre deux utilisateurs | Le fichier est signé visuellement par sa version ; comparer le SHA-256 avant diffusion |

## 3. Service worker (hors ligne)

`sw.js` met en cache l'écran de l'application (index, manifeste) en stratégie « réseau d'abord,
cache en secours ». Il ne touche jamais aux données de visite, qui restent en `localStorage` /
IndexedDB. Il ne s'enregistre que sur `http(s)` : une ouverture en `file://` (fichier téléchargé)
reste donc autonome sans service worker.

## 4. Authentification et hébergement

- **Pas d'authentification applicative** : l'application n'a pas de comptes. L'accès se fait
  par l'URL du déploiement ; toute personne disposant de l'URL peut lire l'application.
- L'hébergement (GitHub Pages) fournit le HTTPS ; le contrôle des en-têtes HTTP (HSTS,
  `X-Content-Type-Options`, `Referrer-Policy`, `frame-ancestors`) n'est pas disponible
  côté Pages : la CSP intégrée au fichier couvre le reste (la directive `frame-ancestors`
  est ignorée en `meta` — elle doit être posée en en-tête par le hébergeur).
- Recommandation forte : **double authentification** sur le compte GitHub, branche `main`
  protégée, alerte sur les modifications de `index.html`.

## 5. Données au repos

Les visites sont stockées localement (`localStorage`) et les photos dans IndexedDB, **en clair**.
À l'usage :

- protéger l'appareil (code d'écran, verrouillage automatique) ;
- ne pas exporter sur un support partagé non chiffré ;
- vider les données (`🗑️ Effacer toutes les données locales`) sur un appareil prêté.

## 6. En cas d'incident

1. **Fichier altéré** : comparer le fichier reçu au SHA-256 de la version publiée ; ne jamais ouvrir
   un `.html` reçu d'une source non vérifiée.
2. **Export suspect** : un PDF/Word/JSON contenant des liens inattendus → ne pas l'ouvrir sur un
   poste de travail ; le fichier est produit localement, sans insertion de liens externes.
3. **Appareil compromis** : vider les données locales, réinstaller, exporter les visites utiles
   avant réinitialisation.
4. **Compromission du dépôt GitHub** : restaurer `main` depuis le commit précédent, réactiver
   les protections, invalider les sessions.

## 7. Limites assumées

- Pas de chiffrement au repos : les données locales sont lisibles par toute application
  exécutée sur le même appareil.
- Pas de chiffrement des exports PDF/Word/JSON (plans prévus éventuellement).
- Pas de verrouillage applicatif : protection repose sur l'appareil.
