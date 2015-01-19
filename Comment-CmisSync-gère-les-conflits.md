Scenario:

1. Deux utilisateurs UserA et UserB synchronisent un fichier nommé logo.jpg.
2. Les deux utilisateurs travaillent hors ligne, et modifie le fichier logo.jpg.
3. L'utilisateur UserA reviens en ligne. CmisSync envoie au serveur la version de l'utilisateur UserA du fichier logo.jpg.
4. L'utilisateur UserB revient en ligne. CmisSync essaye d'envoyer sa version du fichier logo.jpg sur le serveur, mais constate que le fichier a déjà été mis à jour par l'utilisateur UserA.
5. Sur l'ordinateur de l'utilisateur UserB, CmisSync renomme le fichier logo.jpg en logo.jpg_UserB-version and télécharge la version de l'utilisateur UserA.
6. L'utilisateur UserB dispose maintenant de deux versions, et doit effectuer l'une de ces actions:
 a: Conserver la version de UserA: Supprimer le fichier logo.jpg_UserB-version et conserver uniquement le fichier logo.jpg.
 b: Conserver la version de UserB: Supprimer le fichier logo.jpg de l'utilisateur UserA et renommer le fichier logo.jpg_UserB-version en logo.jpg
 c: Fusionner les deux versions dans le fichier logo.jpeg, puis supprimer le fichier logo.jpg_UserB-version.

CmisSync prévient la création de fichier conflictuel de la même façon.

Dans la plupart des cas, il est une bonne idée de résoudre les problèmes de synchronisation dès que possible. Si d'autre conflits surviennent avant que la fusion ne soit accompli, CmisSync préviens les nouveaux conflits de la même manière, et ajout un suffixe du style `_UserB-version (1)`.