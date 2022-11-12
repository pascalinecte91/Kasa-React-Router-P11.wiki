## **Pour projet déjà existant : **  sinon suivre git init donné par gituh à la creation d'un repo

1/ Aller dans son projet  cd: mon_projet
- npm install -D gh-pages  (verifier dans fichier package.json  "devDependencies": {"gh-pages": ""}
- Ajouter la page d'accueil ou s'ouvrir l'app: add:  "homepage": "https://pascalinecte91.github.io/Kasa-React-Router-P11",
-  Ajouter un script :  "deploy": "gh-pages -d build"  ( pas de , si c'est le dernier )
- git add .
- Faire un commit
- Si vous etes sur la branch Master , en creer une main
- Creer le dossier build : npm run build
- npm run deploy

redeployed  app = npm run deploy

SI OK  = Published

une branche a ete cree gh-pages  (dossier build integré)

- Aller dans setting,  verifier branch gh-pages   /Root   save si besoin


## DONE   Wait ! ##

