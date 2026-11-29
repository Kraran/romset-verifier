# Changelog

## 1.2.0 — 2026-11-30

Grosse mise à jour de fiabilité : les fichiers ne sont plus jamais perdus, les gros ISO se scannent en quelques secondes, nouvelle interface, et les DAT Redump viennent de la source officielle.

### Sécurité des fichiers
- Aucune opération ne supprime plus un fichier avant d'avoir écrit son remplaçant : écritures via fichier temporaire, et suppressions vers une corbeille `<ROMs>/.rsv_trash/`.
- Renommer ou réparer un membre d'un ZIP ne touche plus aux autres membres ; les `.7z` ne sont jamais modifiés.
- Les `.cue`, `.gdi` et `.m3u` sont mis à jour quand un fichier qu'ils citent est renommé.
- Une action lancée sur un ancien scan (onglet resté ouvert, double clic) est refusée au lieu d'agir sur le mauvais fichier.
- Le serveur n'accepte que les requêtes de l'application elle-même (127.0.0.1).

### Scan
- **Case « ISO nom + taille »** (cochée par défaut) : les fichiers de 64 Mo et plus ne sont jamais lus en scan rapide. Ils sont identifiés par nom exact, nom approchant, début de nom ou taille unique, sinon signalés « non identifiés » sans être lus (et jamais supprimés en masse).
- **Cache des CRC** : un CRC calculé une fois est réutilisé tant que le fichier ne change pas (Outils → Cache des CRC pour le vider).
- **Barre de progression** : étape, fichier en cours avec son pourcentage, débit, temps restant, bouton Annuler.
- Gros fichiers relus **un par un**, en lecture séquentielle, quand on demande le CRC réel (fini le « seek storm » sur NAS).
- **Vérification approfondie** : décompresse les archives et recalcule les CRC pour détecter la corruption.
- Lecture des archives `.7z`.
- Statuts plus fiables (doublons, ZIP mal nommés rattachés à leur jeu, jeux multi-disques).

### Interface
- Nouveau style, identique à Gamelist Media Editor : polices et icônes intégrées (fonctionne hors ligne).
- Grand tableau détaillé : état, jeu, région, fichier trouvé (ZIP → ROM), taille, CRC du DAT et du fichier côte à côte, problème expliqué en clair, actions au survol.
- Barre de complétude, raccourcis clavier (Ctrl+F, Ctrl+A, R, Suppr, Échap).
- Un fichier « Bad » qui porte le nom d'un jeu manquant est rattaché à ce jeu (« bon nom, mauvais contenu »).

### DAT
- **Redump depuis redump.org** (source officielle, un DAT par système).
- **No-Intro** : bouton « Importer… » pour installer le pack quotidien officiel de DAT-o-MATIC ; la date du miroir GitHub est affichée, avec un avertissement s'il est en retard.
- Une mise à jour remplace l'ancienne version du DAT (gardée dans `cache/superseded_dats/`) et met les profils à jour.
- Catalogue : pastilles « À jour » / « Mise à jour dispo ».
- Le bon DAT est choisi pour chaque système (Game Boy ≠ Game Boy Color, NES ≠ Super Nintendo, PlayStation ≠ PS2…).
- Les DAT Redump de jeux CD (.cue + .bin) ne sont plus pris pour des sets arcade.
- Téléchargements vérifiés : un transfert coupé ne remplace plus un DAT valide.

### Divers
- Lanceurs Windows, Linux et Electron plus robustes ; désinstallation sûre.
- 13 langues complétées.
- 145 tests automatisés.

## 1.1.0-beta — 2026-08-28

- Fenêtre application (Edge/Chrome/Brave, sans barre d'adresse)
- Filtres mots-clés DAT (inclure / exclure)
- Réparation arcade : CRC partagés et noms DAT répétés
- Colonnes redimensionnables
- Dialogues style Gamelist Media Editor
- 13 langues

## 1.0.0-beta — 2026-08-16

Première bêta publique : scan No-Intro / Redump / MAME / FBNeo, réparation non-merged, profils RetroBat.
