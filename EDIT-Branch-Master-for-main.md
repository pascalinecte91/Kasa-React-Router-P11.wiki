Modifier la branche par défaut du dépôt de référence

-Il faut se rendre dans les settings de votre dépôt
-Puis aller dans la gestion des branches
-Changer le nom de la branche par défaut
-Modifier la branche par défaut du dépôt local

Si vous avez cloné en local votre dépôt avant d’avoir changé la branche par défaut sur ce dernier, vous devez faire le changement de nom également en local. Pour cela, on rentre dans le dépôt sur notre PC et on change le nom de la branche **master** pour **main**:

cd mon_super_projet
git branch -m master main

Il ne vous reste plus qu’a indiquer à git que votre branche main locale correspond à la branche main distante et que cette dernière est la branche principale.

git fetch origin
git branch -u origin/main main
git remote set-head origin -a

-----------------------------------------


