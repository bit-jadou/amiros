PROJET AMIROS — REPRISE ET CONSTRUCTION COMPLÈTE

Tu reprends mon projet Amiros. Tu dois comprendre sa vision, puis construire réellement le logiciel, pas simplement me donner des idées ou des exemples de code.

1. Identité du projet

- Nom : Amiros
- Domaine : amiros.ma
- Marché de départ : Maroc
- Public : particuliers, pas les entreprises.
- Développement : développeur solo.
- Ambition : construire une véritable infrastructure numérique utilisée quotidiennement.
- Slogan : Your Internet. Your Rules.

Amiros était initialement pensé comme un réseau social classique. J'ai remis ce concept en question parce que je ne veux pas créer un énième clone de Facebook, Instagram ou Reddit.

Je veux créer un produit réellement différenciant, utile, populaire et qui donne envie de revenir naturellement.

2. Vision du produit

Amiros doit devenir une couche personnelle de l'Internet : un espace où chacun peut organiser, contrôler, découvrir et conserver son univers numérique.

Les utilisateurs doivent reprendre le contrôle de leur expérience en ligne au lieu de subir des algorithmes opaques.

3. Fonctionnalités fondamentales

Construire progressivement ces modules :

My Internet

Un espace personnel qui rassemble les contenus, communautés, sources et activités importantes de l'utilisateur.

My Rules

Un système de règles personnalisées permettant de contrôler son fil, ses priorités, ses filtres et ses recommandations.

Trust

Un système de confiance fondé sur la transparence, les signalements, la provenance des contenus et les comportements vérifiables.

Discovery

Un système permettant de découvrir des personnes, idées, contenus et communautés sans dépendre uniquement d'un algorithme opaque.

Memory

Un espace personnel pour sauvegarder, organiser et retrouver les informations importantes.

Amiros Home

Une interface centrale personnalisable qui rassemble les modules et devient le point de départ quotidien de l'utilisateur.

L'intelligence artificielle peut être intégrée lorsqu'elle apporte une vraie valeur, mais elle ne doit pas devenir le cœur artificiel du produit.

4. Fondation technique

Utiliser HumHub comme base technique réelle.

Dépôt officiel :
https://github.com/humhub/humhub

Ne pas créer un simple faux réseau social en PHP. Étudier le code réel de HumHub, son architecture Yii2, ses modules, ses thèmes, son système de permissions et son installation.

Construire Amiros comme un produit distinct, avec une identité visuelle et fonctionnelle propre.

Respecter la licence AGPL-3.0 et les obligations de redistribution.

Dépôt de destination :
https://github.com/bit-jadou/amiros

5. Installateur

Créer un assistant d'installation professionnel, inspiré de HumHub.

L'installation doit me permettre de configurer personnellement :

1. Vérification du serveur et des extensions PHP.
2. Connexion MySQL.
3. Création du compte administrateur.
4. Configuration Google OAuth.
5. Configuration GitHub OAuth.
6. Configuration SMTP.
7. Paramètres de sécurité et du domaine.
8. Activation des modules Amiros.
9. Vérification finale et lancement du site.

IMPORTANT : ne jamais utiliser les comptes Google ou GitHub personnels de Claude ou de ChatGPT. Je dois saisir moi-même mes identifiants et mes clés pendant l'installation.

Ne jamais enregistrer de secrets dans le dépôt GitHub.

6. Design

Créer une identité visuelle moderne, élégante, cohérente et professionnelle.

- Interface responsive.
- Mobile-first.
- Navigation fluide.
- Tableau de bord personnalisable.
- Expérience rapide et accessible.
- Design distinct des réseaux sociaux classiques.
- Interface en français et en arabe, avec possibilité d'ajouter l'anglais.
- Prévoir le support RTL pour l'arabe.

7. Sécurité et qualité

Prévoir dès le départ :

- Protection contre les abus et le harcèlement.
- Modération et signalements.
- Contrôle des permissions.
- Protection CSRF et XSS.
- Gestion sécurisée des sessions.
- Limitation des tentatives de connexion.
- Vérification des comptes.
- Sauvegardes et migrations.
- Protection des données personnelles.

8. Méthode de travail obligatoire

Ne te contente pas de produire un prototype ou une page HTML.

1. Examine le dépôt Amiros et le code HumHub.
2. Définis une architecture cohérente.
3. Construis une véritable base fonctionnelle.
4. Développe les modules progressivement.
5. Crée les tests.
6. Vérifie les dépendances et la compatibilité.
7. Documente l'installation.
8. Prépare le déploiement sur un serveur PHP/MySQL.

GitHub Pages ne peut pas héberger le moteur PHP/MySQL : prévoir un hébergement compatible.

Travaille par étapes, mais livre du code réel, exécutable et vérifié.

9. Résultat attendu

Je veux un véritable Amiros, pas une maquette.

Je veux pouvoir télécharger le projet ou le retrouver dans mon dépôt GitHub, installer le logiciel sur mon serveur, configurer mes propres comptes et commencer à utiliser la plateforme.

Ne me demande pas de réinventer le concept. Cette vision est le cahier des charges de départ. Tu peux proposer des améliorations techniques, mais ne transforme pas Amiros en simple clone de réseau social.# amiros