IA LOCALE — VERSION IPHONE PWA 0.1

CE QUI EST DÉJÀ FONCTIONNEL
- Interface adaptée au téléphone.
- Installation comme application web depuis Safari.
- Conversations enregistrées dans IndexedDB sur l'appareil.
- Import de fichiers TXT, MD, CSV, JSON et HTML avec recherche locale dans leur texte.
- Conservation des fichiers PDF, DOCX et ZIM dans le stockage local (leur lecture complète n'est pas encore intégrée).
- Export et restauration d'une sauvegarde JSON.
- Mise en cache de l'interface pour un usage hors ligne après le premier chargement.

CE QUI N'EST PAS ENCORE FAIT
- Le modèle d'IA local (Ollama ne tourne pas sur iPhone).
- Lecture/indexation des PDF, DOCX et archives ZIM.
- Import direct de la base SQLite de la version Windows.
- Synchronisation/outil de transfert automatisé depuis le PC.
- La recherche web et les clés API.

INSTALLATION / TEST
Une PWA doit être servie depuis une origine HTTPS (ou localhost pour le développement). Ouvrir index.html directement depuis Fichiers ne suffit pas pour installer et mettre en cache correctement l'application.

Pour tester gratuitement :
1. Créer un dépôt GitHub privé ou public et y déposer le contenu de ce dossier.
2. Activer GitHub Pages (Settings > Pages > Deploy from a branch).
3. Ouvrir l'URL HTTPS obtenue dans Safari sur l'iPhone.
4. Appuyer sur Partager > Ajouter à l'écran d'accueil > Ajouter.
5. Ouvrir l'icône, importer un petit fichier texte, créer une discussion, puis activer le mode avion et vérifier que l'interface et les données restent accessibles.

Attention : le stockage du navigateur peut être supprimé par iOS ou par l'utilisateur. Exporter régulièrement une sauvegarde et la conserver dans Fichiers/iCloud Drive.

SÉCURITÉ
Ne pas publier de clés API, de config.json contenant des secrets, ni de bibliothèques privées dans un dépôt public.
