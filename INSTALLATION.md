# Mise en route – Tableau de bord central

Compte 15 minutes. À faire depuis le compte Google **ComptaSkills** (celui qui possède les Sheets et l'agenda pro).

Sheet (déjà créé) : « Tableau de bord central »
https://docs.google.com/spreadsheets/d/1LsaJnnUyaeWWNmkMAofDALLuxsTtWKuQJq4yqXRkWTw/edit

Ce script **n'écrit que dans ce Sheet**. Les Sheets Projets perso, Pilotage pro et Lancement sont seulement lus.

## 1. Partager ton agenda perso avec le compte ComptaSkills

Depuis ton compte Google **perso**, sur ordinateur (pas possible depuis l'appli mobile) :

1. Ouvre https://calendar.google.com
2. À gauche, survole ton agenda perso > **⋮** > **Paramètres et partage**.
3. **Partager avec des personnes ou des groupes spécifiques** > **Ajouter des personnes** : l'adresse du compte ComptaSkills.
4. Autorisation : **Voir tous les détails des événements**. Envoyer.
5. Côté compte ComptaSkills, ouvre le mail reçu et clique sur le lien pour ajouter l'agenda (pas obligatoire, mais ça aide).

Note l'adresse Gmail de ton agenda perso : c'est son identifiant (étape 2).

## 2. Coller le script

1. Dans le Sheet : **Extensions > Apps Script**.
2. Efface le contenu de `Code.gs`, colle le fichier `Code.gs` fourni.
3. En haut du fichier, dans `AGENDAS`, remplace l'`id` vide de la ligne `perso` par ton adresse Gmail perso :
   `{ cle: 'perso', nom: 'Perso', id: 'ton.adresse.perso@gmail.com' },`
   (Si tu le fais plus tard : le tableau marche quand même, l'agenda perso est simplement indiqué « pas encore configuré ».)
4. Enregistre (icône disquette).
5. **⚙️ Paramètres du projet** (roue à gauche) : vérifie que le fuseau horaire est **(GMT+01:00) Paris**. C'est lui qui décide quand la semaine change.
6. Choisis la fonction **initialiser** puis **Exécuter**.
7. Autorisations demandées : **Sheets** et **Agenda**. Écran « Google n'a pas validé cette application » : *Paramètres avancés > Accéder au projet (non sécurisé)* > **Autoriser**.
   Google affiche « voir, modifier… toutes vos feuilles de calcul » : c'est le seul niveau d'autorisation qui permet de lire un autre Sheet. Le code, lui, n'écrit que dans « Tableau de bord central ».
8. **Journal d'exécution** : il affiche `Agenda Pro : OK`, `Agenda Perso : OK` (ou la raison du problème) et `Ta clé secrète : xxxxxxxx`. Copie la clé.

Si la clé fuite un jour : exécute **changerCle**, puis recolle la nouvelle clé dans la page.

## 3. Déployer en application Web

1. **Déployer > Nouveau déploiement** > roue dentée > **Application Web**.
   - Exécuter en tant que : **Moi**
   - Qui a accès : **Tout le monde** (sans la clé, le script ne renvoie rien)
2. **Déployer**, copie l'URL qui finit par `/exec`.

Après toute modification du script : **Déployer > Gérer les déploiements > crayon > Version : Nouvelle version**.

## 4. Mettre la page en ligne

1. Crée le repo **public** `comptaskills/tableau-de-bord` sur GitHub.
2. **Add file > Upload files** : dépose `index.html`, **Commit**.
3. **Settings > Pages** : Source **Deploy from a branch**, Branch **main**, dossier **/ (root)**, **Save**.
4. Après 1 à 2 minutes : https://comptaskills.github.io/tableau-de-bord/

Le repo ne contient que la page : aucune donnée, aucune URL de script, aucune clé.

## 5. Brancher la page

1. Ouvre https://comptaskills.github.io/tableau-de-bord/
2. **⚙️ Connexion** : colle l'URL `/exec` et la clé, **Enregistrer et charger**.
3. À refaire une fois par appareil.

---

## Les routines

- **Onglet « Liste routines »** = ta liste. Modifie-la librement :
  - Fréquence : `quotidien` (une case par jour) ou `hebdo` (une case dans la semaine)
  - Jour_cible : `tous` (n'importe quel jour) ou `lun`…`dim` (pour une routine hebdo à faire un jour précis)
  - Active : `non` pour mettre une routine de côté sans la supprimer
  - Garde un ID différent pour chaque routine (il sert à suivre l'historique).
- **Onglet « Routines »** = l'historique, rempli tout seul. Chaque lundi (au premier chargement de la page), le script ajoute les lignes de la nouvelle semaine, toutes à « non ». Les semaines passées restent : n'efface pas ces lignes, c'est ton suivi sur 3 mois.
- Une routine ajoutée en milieu de semaine apparaît tout de suite.
- La page montre en bas le % de cases cochées des 13 dernières semaines.

## Ce que montrent les tuiles

| Tuile | Chiffre | Détail |
|---|---|---|
| Projets perso | tâches « en cours » | « à faire », « en pause », et tâches ouvertes par projet. Pas de « en retard » : ce Sheet n'a plus de colonne Deadline. |
| Pilotage pro | tâches non faites | en retard / cette semaine / en cours, + CA 7 jours (onglet Ventes si alimenté, sinon dernière saisie KPIs) |
| Lancement | % de tâches « Terminé » | même calcul que la page Lancement |

Un clic sur une tuile ouvre le tableau de bord détaillé.
