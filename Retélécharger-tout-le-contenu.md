Dans certains cas exceptionnels (ex: changement de convention pour les noms locaux), il peut être nécessaire de re-télécharger tout le contenu d'un répertoire synchronisé. Voici comment faire:

1. Arrêtez CmisSync.
2. Supprimez le fichier `.cmissync` correspondant au répertoire synchronisé. Ce fichier se trouve dans votre répertoire de configuration, par exemple `C:\Users\nico\AppData\Roaming\cmissync\`.
3. Supprimez tout le contenu du répertoire synchronisé (par exemple si c'est `C:\CmisSync\mondossier` alors supprimez tout le contenu de `mondossier`, mais pas `mondossier` lui-même.
4. Si nécessaire, mettez à jour CmisSync.
5. Démarrez CmisSync.