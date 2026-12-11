# Vibe coding et collaboration · UX UI 2e année

L'École de design Nantes Atlantique · Media Design lab

Ce dépôt est le point de départ du cours. Suivez les étapes **dans l'ordre**, en même temps que la classe. Cochez au fur et à mesure dans votre tête… ou sur papier.

- [Séance 5 · Examen individuel](#séance-5--examen-individuel)
- [Séance 4 · Données, serveur et déploiement](#séance-4--données-serveur-et-déploiement)
- [Séance 3 · Tickets et collaboration](#séance-3--tickets-et-collaboration)
- [Séance 2 · Structurer et spécifier](#séance-2--structurer-et-spécifier)
- [Séance 1 · Votre environnement et votre première page en ligne](#séance-1--votre-environnement-et-votre-première-page-en-ligne)
- [En cas de problème](#en-cas-de-problème)

---

## Séance 5 · Examen individuel

> Pouvez-vous mener un projet de A à Z avec GitHub et Copilot ?

**1 h 30, seul ou seule, tout sur github.com.** Copilot est autorisé (c'est même demandé), comme toute la documentation du cours et d'internet. On ne communique pas avec les autres. Suivez les parties **dans l'ordre** : chacune prépare la suivante.

> ⚠️ **Deux dépôts, ne les confondez pas.** Il y a le dépôt du lab (le modèle, adresse en `github.com/MediaDesignLab-EDNA/…`) et **votre** dépôt (`github.com/votre-pseudo/examen-vibe-coding`). **Tout votre travail se fait dans le vôtre.** Avant chaque geste (commit, branche, ticket, pull request, fusion), regardez l'adresse en haut du navigateur : le nom avant la barre doit être **votre pseudo**, jamais `MediaDesignLab-EDNA`. Sur une pull request, regardez aussi `base repository` : c'est **votre** dépôt. Vous n'avez pas à modifier le dépôt du lab : si vous y avez écrit quelque chose, prévenez l'enseignant.
>
> Vous avez fait un « Fork » au lieu de « Use this template » ? Ce n'est pas grave, mais surveillez-vous : sur un fork, GitHub propose par défaut d'ouvrir vos pull requests vers le dépôt du lab. Changez **base repository** pour votre dépôt avant de cliquer sur **Create pull request**.

**Le projet** : La Rustine, un atelier vélo associatif (fictif), a un site illisible. Vous refaites sa page d'accueil pour Inès, une étudiante qui la consulte sur son téléphone, en passant par toutes les étapes du travail d'un designer dans une équipe web : un dépôt, des commits, une relecture, un ticket, une branche, Copilot, une pull request, une fusion, un site en ligne.

| Partie | Ce que vous faites | Durée conseillée | Points |
| --- | --- | --- | --- |
| 1 | Votre dépôt et son adresse en ligne | 10 min | 2 |
| 2 | Votre charte, à la main | 15 min | 1,5 |
| 3 | Relire et corriger la proposition du stagiaire | 20 min | 4 |
| 4 | Le ticket | 10 min | 1 |
| 5 | La refonte avec Copilot, jusqu'à la fusion | 30 min | 2 |
| 6 | Vérifier en ligne et rendre | 5 min | 1,5 |
| | **La conception** : réponse au brief, hiérarchie, charte, regard critique (noté par l'enseignant) | | **8** |

Les 12 points de process sont relevés automatiquement dans votre dépôt : **une étape qui n'est pas dans GitHub n'existe pas**.

### 1 · Votre dépôt et son adresse en ligne

- [ ] Ouvrez le modèle : https://github.com/MediaDesignLab-EDNA/examen-vibe-coding
- [ ] **Use this template › Create a new repository** : **Owner** votre compte (pas l'organisation), nom `examen-vibe-coding`, **Public**, puis **Create repository**.
- [ ] **Settings › Pages** : **Deploy from a branch**, **main**, **/ (root)**, **Save**. Votre site sera à l'adresse `https://votre-pseudo.github.io/examen-vibe-coding/` (une à deux minutes après chaque modification de `main`).
- [ ] **Premier commit, à la main** : ouvrez `README.md`, crayon, remplacez les deux lignes entre crochets (votre nom et l'adresse de votre site). **Commit changes…**, message `Complète le README`, dans `main`.
- [ ] Une minute après, un robot dépose la proposition du stagiaire de l'association : le menu des branches (`main`, au-dessus des fichiers) doit afficher `stagiaire-infos-pratiques`.

  > Pas de branche au bout de deux minutes ? **Actions › Proposition du stagiaire › Run workflow › Run workflow**. Si l'onglet Actions demande d'activer les workflows, acceptez.

### 2 · Votre charte, à la main

C'est votre travail de designer : **sans Copilot**.

- [ ] Lisez `BRIEF.md` (la demande du client et Inès, la personne visée) et parcourez `contenu.md` (tous les textes du client).
- [ ] Ouvrez votre site sur votre téléphone, en vous mettant à la place d'Inès : qu'est-ce qui la bloque ?
- [ ] Ouvrez `DESIGN.md`, crayon, et remplacez **chaque** « À compléter ». Vérifiez le contraste de vos couleurs : https://webaim.org/resources/contrastchecker/ (au moins 4,5:1).
- [ ] **Commit changes…**, message `Définit la charte pour Inès`, dans `main`.

### 3 · Relire et corriger la proposition du stagiaire

Léo, stagiaire de l'association, a préparé une page « Infos pratiques ». Avant qu'elle entre dans le site, vous la relisez : **elle contient trois erreurs**.

- [ ] **Pull requests › New pull request** : `base: main` ← `compare: stagiaire-infos-pratiques`, **Create pull request**. Titre : `Ajoute la page Infos pratiques` (laissez `Closes #` vide : aucun ticket n'est concerné).
- [ ] Onglet **Files changed** : lisez la page en la comparant à `contenu.md` et aux règles d'`AGENTS.md`. Cherchez ce qui est faux, ce qui est oublié, ce qui est illisible.
- [ ] Pour chaque erreur : survolez la ligne, **+** bleu, « J'ai vu : … J'attendais : … », **Start a review** (puis **Add review comment**).
- [ ] **Review changes › Comment** (on ne peut pas approuver sa propre pull request), **Submit review**.
- [ ] **Corrigez dans la branche du stagiaire** : menu des branches › `stagiaire-infos-pratiques`, ouvrez `infos-pratiques.html`, crayon, corrigez les trois erreurs (avec Copilot si vous voulez). Vérifiez que le menu affiche `stagiaire-infos-pratiques`, puis **Commit changes…**, message `Corrige la page Infos pratiques`.
- [ ] Dans la pull request, votre commit apparaît sous celui de Léo. Tout en bas de **Conversation** : **Merge pull request › Confirm merge**.

### 4 · Le ticket

- [ ] **Issues › New issue › Demande d'évolution** :
  - titre « où + quoi », par exemple `Accueil : Inès ne trouve pas les horaires sur son téléphone` ;
  - **Le problème aujourd'hui** : ce qui gêne Inès, en deux phrases ;
  - **Ce qui devrait se passer** : **trois critères** « quand… → je vois… », vérifiables par quelqu'un d'autre, par oui ou par non.
- [ ] **Create**, et retenez son numéro (par exemple `#2`).

### 5 · La refonte avec Copilot, jusqu'à la fusion

- [ ] **Créez votre branche** : menu des branches › tapez `refonte-accueil` › **Create branch refonte-accueil from main**. Le menu doit afficher `refonte-accueil`.
- [ ] Ouvrez `index.html` (dans votre branche), puis l'icône **Copilot** en haut à droite. Par exemple :

  ```
  Réécris entièrement ce fichier index.html pour répondre à ce ticket :
  [collez le titre et les critères du ticket]
  Suis les fichiers BRIEF.md, DESIGN.md et AGENTS.md de ce dépôt.
  Tous les textes viennent de contenu.md : n'invente rien.
  Ajoute un lien vers infos-pratiques.html.
  Donne-moi le fichier complet, puis le fichier css/style.css complet qui va avec.
  ```

- [ ] **Gardez une trace de chaque demande** (bloc-notes) : vous les recopierez dans la pull request.
- [ ] Copiez le nouveau `index.html` : crayon, tout sélectionner (Cmd/Ctrl + A), coller. **Commit changes…** dans `refonte-accueil`, message `Refait la page d'accueil pour Inès`.
- [ ] Même chose pour `css/style.css` (ouvrez-le dans la branche `refonte-accueil`).
- [ ] Le bandeau jaune **Compare & pull request** (ou **Pull requests › New pull request**, `compare: refonte-accueil`). Remplissez le modèle :
  - **Ticket traité** : `Closes #2` (avec votre numéro, et le mot anglais : c'est lui qui fermera le ticket) ;
  - **Ce qui change** : les fichiers et deux phrases que vous savez redire ;
  - **Mes demandes à Copilot** : collez-les toutes ;
  - **Comment tester** : les critères du ticket ;
  - **Vérifications faites** : seulement celles que vous avez vraiment faites.
- [ ] **Create pull request**, relisez **Files changed** (pas de `contenu.md` ni de `.github/` modifié ?), puis **Merge pull request › Confirm merge**. Le ticket se ferme tout seul.

### 6 · Vérifier en ligne et rendre

- [ ] Deux minutes après la fusion, ouvrez votre site sur votre téléphone : vos trois critères sont-ils remplis ? Le lien « Infos pratiques » fonctionne ? S'il reste du temps et qu'un critère échoue : nouvelle branche, nouvelle demande à Copilot, nouvelle pull request.
- [ ] **Rendez** : https://github.com/MediaDesignLab-EDNA/vibe-coding-inscriptions › **Issues › New issue › Je rends mon examen**, collez l'adresse de votre dépôt, **Create**. Ensuite, ne modifiez plus rien : les commits postérieurs sont signalés.

### Les pièges déjà rencontrés

- **L'adresse du navigateur** : `votre-pseudo/examen-vibe-coding`, jamais `MediaDesignLab-EDNA/examen-vibe-coding`.
- Le menu des branches décide où va votre commit : regardez-le **avant** chaque **Commit changes**.
- `Closes #2`, pas « Ferme #2 » ni `Closes #` sans numéro.
- Sur sa propre pull request : **Comment**, pas **Approve**.
- **Merge pull request** est tout en bas de l'onglet **Conversation**.
- Le site ne change pas ? Attendez deux minutes, rechargez (en navigation privée sur téléphone).

---

## Séance 4 · Données, serveur et déploiement

> Où est rangé le texte de cette page ?

Jusqu'ici, le site du festival tournait dans votre navigateur (Playground). Aujourd'hui, il est sur un serveur, à une vraie adresse : le même site pour tout le monde.

| Votre groupe | Votre dépôt | Le site | L'administration |
| --- | --- | --- | --- |
| Groupe A | https://github.com/MediaDesignLab-EDNA/vibe-coding-groupe-a | https://bac-a-sable.mediadesignlab.fr/nuits-du-quai-a/ | https://bac-a-sable.mediadesignlab.fr/nuits-du-quai-a/wp-admin |
| Groupe B | https://github.com/MediaDesignLab-EDNA/vibe-coding-groupe-b | https://bac-a-sable.mediadesignlab.fr/nuits-du-quai-b/ | https://bac-a-sable.mediadesignlab.fr/nuits-du-quai-b/wp-admin |

Identifiant et mot de passe de l'administration : sur la carte de votre binôme (`binome-1` à `binome-8`).

**Les mots de la séance**

| Le mot | Ce que c'est |
| --- | --- |
| serveur | un ordinateur toujours allumé, qui envoie le site à qui le demande |
| base de données | là où WordPress range le contenu : pages, annonces, comptes |
| déploiement | copier la nouvelle version du code sur le serveur |
| GitHub Actions | le robot de GitHub qui fait le déploiement après chaque fusion |
| secret | un mot de passe rangé dans le dépôt, que le robot utilise sans que personne ne le lise |
| clé SSH | une paire : la clé publique (le cadenas), que l'on donne ; la clé privée, qui ne quitte pas votre ordinateur |
| cloner (clone) | copier un dépôt et tout son historique sur votre ordinateur |
| push / pull | envoyer vos commits sur GitHub / récupérer ceux de GitHub |

### 0 · Tout de suite : lancez l'installation de Git

L'installation peut prendre 5 à 15 minutes : elle se fait pendant qu'on avance, on s'en sert en fin de séance.

- [ ] **Mac** : Cmd + Espace, tapez `Terminal`, Entrée, puis tapez `git --version`. Une fenêtre propose d'installer les outils de développement : **Installer**. Si la réponse est `git version 2.…`, Git est déjà installé.
- [ ] **PC** : https://git-scm.com/download/win, installez avec les options proposées.
- [ ] **Mac et PC** : installez VS Code, https://code.visualstudio.com

### 1 · Le site a une adresse

- [ ] Ouvrez le site de votre groupe (tableau ci-dessus), sur l'ordinateur et sur votre téléphone. Gardez l'onglet ouvert.
- [ ] Descendez tout en bas de la page : notez les sept caractères après « Version ». C'est le début du numéro du dernier commit mis en ligne. Ils changeront après votre fusion.

### 2 · Où est rangé le texte de cette page ?

- [ ] Sur le site, page **Infos pratiques** : « Navette gratuite depuis la gare, toutes les 20 minutes à partir de 18 h. » Prédisez : où est-elle rangée ?
- [ ] Cherchez-la dans le dépôt du groupe : sur github.com, touche `/`, tapez `navette`. Aucun résultat : la phrase n'est pas dans le dépôt.
- [ ] **Connectez-vous à l'administration** : ajoutez `/wp-admin` à l'adresse du site (tableau ci-dessus), identifiant et mot de passe sur la carte de votre binôme. Vous êtes **Éditeur** : vous changez le contenu, pas l'apparence.
- [ ] Menu **Pages** : la phrase est là, avec son auteur et sa date. N'ouvrez pas Infos pratiques : une page ouverte est verrouillée pour les autres binômes.
- [ ] **Articles › Ajouter un article** : un titre et deux phrases sur un artiste du festival, puis **Publier** (en haut à droite). Une annonce par binôme : ne modifiez que la vôtre.
- [ ] Rechargez l'accueil sur votre téléphone : votre annonce est en ligne. Ni commit, ni pull request, ni déploiement : elle est rangée dans la **base de données** du site, avec son auteur et sa date.

### 3 · Contenu ou code ?

- [ ] Les douze messages du client (projetés, lettres A à L) : rangez les lettres en trois colonnes, dans votre journal.
  - **Administration** : le contenu (un texte, un horaire, une annonce).
  - **Dépôt** : l'apparence, c'est-à-dire le thème, donc un ticket.
  - **Ni l'un ni l'autre** : le serveur, une extension, un développeur back-end.
- [ ] On corrige ensemble. Puis chaque binôme reçoit une demande qui touche le dépôt (projetée) : c'est la vôtre pour la suite. Les demandes de contenu, l'enseignant les règle en direct dans l'administration.

### 4 · De la fusion au site en ligne

Les gestes de la séance 3, plus un septième : la mise en ligne.

1. [ ] **Ticket** : Issues › New issue › **Proposer une amélioration**. Jalon (Milestone) : « Retours du client · séance 4 ».
2. [ ] **Branche** : le numéro du ticket et deux mots, sans espace, accent ni guillemets (par exemple `12-boutons-lampion`).
3. [ ] **Modification** : prédisez le fichier (tout est dans `theme/festival-child/`), puis demandez à Copilot, comme en séance 3.
4. [ ] **Pull request** : `Closes #12`, avec votre numéro de ticket.
5. [ ] **Revue** : le binôme suivant relit votre pull request (le binôme 1 relit celle du binôme 8) : **Preview**, puis **Approve**.
6. [ ] **Fusion** : tout en bas de l'onglet **Conversation**, **Merge pull request**, puis **Confirm merge**.
7. [ ] **Mise en ligne** : onglet **Actions** du dépôt, ligne « Déployer le thème ». Comptez environ une minute. Plusieurs fusions rapprochées font la queue (« Waiting ») : chacune attend la précédente.

- [ ] **Vérifiez** : le numéro du commit de fusion (dans l'historique de `main`) commence par les mêmes sept caractères que la version en bas du site. Votre modification se voit, sur téléphone et sur ordinateur.
- [ ] **Croix rouge dans Actions ?** Le site garde la version d'avant : rien n'est cassé en ligne. Cliquez sur l'étape en rouge, lisez son message, prévenez l'enseignant.

### 5 · Les clés du serveur

Le robot de GitHub entre sur le serveur avec un mot de passe rangé dans un **secret** du dépôt. Vous, vous allez parler à GitHub depuis votre ordinateur avec une **clé SSH**.

- [ ] Ouvrez un terminal : **Terminal** sur Mac, **PowerShell** sur PC.
- [ ] **Créez votre paire de clés** (remplacez `votre-pseudo-github` par le vôtre) :

  ```
  ssh-keygen -t ed25519 -C "votre-pseudo-github"
  ```

  Entrée pour l'emplacement proposé, puis une phrase de passe, deux fois : rien ne s'affiche quand vous tapez, c'est normal. Retenez-la. « Overwrite (y/n)? » : tapez `n`, vous avez déjà une clé, gardez-la.
- [ ] **Affichez votre clé publique**, puis copiez toute la ligne, de `ssh-ed25519` jusqu'à votre pseudo :

  ```
  cat ~/.ssh/id_ed25519.pub
  ```

  Jamais le fichier sans `.pub` : c'est la clé privée, elle reste sur votre ordinateur.
- [ ] **Donnez-la à GitHub** : photo de profil › **Settings** › **SSH and GPG keys** › **New SSH key**. Title : `Mon ordinateur`, Key type : Authentication Key, Key : collez la ligne, puis **Add SSH key**.
- [ ] **Testez la connexion** :

  ```
  ssh -T git@github.com
  ```

  L'empreinte affichée doit finir par `…UvCOqU` (c'est bien GitHub) : tapez `yes`, puis votre phrase de passe. Réponse attendue : « Hi votre-pseudo! You've successfully authenticated… ».
- [ ] Votre clé publique est… publique : ouvrez `https://github.com/votre-pseudo.keys`. La clé publique se montre ; la clé privée, jamais.

**Travailler sur votre ordinateur, avec votre journal**

- [ ] **Clonez votre journal** : sur GitHub, ouvrez votre `journal-vibe-coding`, bouton **Code**, onglet **SSH**, copiez l'adresse. Dans le terminal :

  ```
  cd Documents
  git clone git@github.com:votre-pseudo/journal-vibe-coding.git
  ```

- [ ] **Ouvrez-le dans VS Code** : File › Open Folder › Documents › `journal-vibe-coding`.
- [ ] **Présentez-vous à Git**, une seule fois par ordinateur : dans VS Code, Terminal › New Terminal, puis :

  ```
  git config --global user.name "Prénom Nom"
  git config --global user.email "adresse-de-votre-compte-github"
  ```

- [ ] **Créez `seance-4.md`** dans VS Code, écrivez `# Séance 4`, enregistrez (Cmd ou Ctrl + S), puis **envoyez-le** :

  ```
  git add seance-4.md
  git commit -m "Commence le journal de la séance 4"
  git push
  ```

  Commit : enregistré sur votre ordinateur. Push : envoyé sur GitHub, avec votre clé. Rechargez votre journal sur GitHub : le fichier est là.
- [ ] **Dans l'autre sens** : modifiez une ligne du README de votre journal sur github.com (**Commit changes**), puis dans le terminal :

  ```
  git pull
  ```

  La ligne arrive sur votre ordinateur. Pull avant de travailler, push après : c'est la boucle de la séance 5.

### 6 · Avant de partir

- [ ] Dans VS Code, complétez `seance-4.md` :

  ```markdown
  # Séance 4 · Données, serveur et déploiement

  1. Où est rangé le texte de la page Programme ? Et celui du pied de page ?
  2. Une demande réglée dans l'administration, une dans le dépôt : qu'est-ce qui change ?
  3. La version en bas du site après votre fusion, et ce qu'elle désigne :
  4. Avec quoi le robot de GitHub entre-t-il sur le serveur, et où est-ce rangé ?
  5. Votre clé SSH : laquelle avez-vous donnée à GitHub, laquelle gardez-vous ?
  ```

- [ ] Ajoutez `- [Séance 4](seance-4.md)` au sommaire du README, puis `git add .`, `git commit -m "Ajoute mes notes de la séance 4"`, `git push`.
- [ ] **Pour la séance 5** : vous travaillerez sur votre ordinateur, avec Copilot dans VS Code. Vérifiez que votre offre GitHub Education est validée (https://education.github.com) : elle donne Copilot Student, plus généreux que Copilot Free.

---

## Séance 3 · Tickets et collaboration

> « Ça ne marche pas » : qu'est-ce que ça veut dire ?

Jusqu'ici, chacun son site. Aujourd'hui, seize personnes travaillent sur le même : le site du festival fictif **Les Nuits du Quai**. Tout se fait sur github.com, sans codespace.

| Votre groupe | Votre dépôt | Le site |
| --- | --- | --- |
| Groupe A | https://github.com/MediaDesignLab-EDNA/vibe-coding-groupe-a | [Voir le site du groupe A](https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/MediaDesignLab-EDNA/vibe-coding-groupe-a/main/playground/blueprint.json) |
| Groupe B | https://github.com/MediaDesignLab-EDNA/vibe-coding-groupe-b | [Voir le site du groupe B](https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/MediaDesignLab-EDNA/vibe-coding-groupe-b/main/playground/blueprint.json) |

**Les mots de la séance**

| En français | Dans GitHub | Ce que c'est |
| --- | --- | --- |
| ticket | issue | un problème ou une demande, écrit pour quelqu'un qui n'était pas là |
| jalon | milestone | un lot de tickets à finir pour une date |
| branche | branch | une copie de travail, à côté de la version de référence (`main`) |
| pull request | pull request | une demande de fusion : « voici ce que je propose, vérifiez-le » |
| revue | review | la relecture d'une pull request, avant la fusion |
| fusion | merge | la correction entre dans `main` |

### 1 · Le projet commun (sur github.com)

- [ ] Ouvrez le dépôt de votre groupe (tableau ci-dessus).
- [ ] **Explorez le dépôt, en binôme et sans IA.** Notez vos réponses, on corrige ensemble :
  1. De quelle couleur sont les liens du site ? Dans quel fichier ?
  2. Quel est le thème parent ? Où est-ce écrit ?
  3. Quel fichier affiche la version en bas de page ?
  4. Quelles règles l'IA doit-elle suivre dans ce projet ?
  5. Que veut le client, en une phrase ?
  6. Quels types de tickets peut-on ouvrir ?
- [ ] Dans le README du dépôt, cliquez sur **Voir le site**, sur l'ordinateur puis sur votre téléphone. Le site met une vingtaine de secondes à s'ouvrir (« Preparing WordPress »).

> **WordPress Playground** : un WordPress complet qui tourne dans votre navigateur, sans serveur ni compte. Chaque ouverture du lien recrée le site à partir du dépôt : ce que vous changez dans Playground ne va pas dans le dépôt. On corrige dans le dépôt, jamais dans Playground.

### 2 · Du message flou au ticket

Votre numéro de binôme est votre numéro de message du client (projeté en classe).

- [ ] Ouvrez **Voir le site** sur votre téléphone et sur l'ordinateur. Cherchez ce que le client veut dire, page par page.
- [ ] Relisez le message : il dit où regarder (sur téléphone, en bas de page, avec la touche Tab…).
- [ ] Reproduisez le bug deux fois, puis faites une capture d'écran (Mac : Cmd + Maj + 4 · PC : Windows + Maj + S).
- [ ] Dans le dépôt : **Issues › New issue › Signaler un bug**.
- [ ] Un titre « où + quoi », par exemple : `Programme : horaires illisibles le soir`.
- [ ] Remplissez les six champs. « Ce qui devrait se passer » décrit ce que voit le visiteur, pas la solution, et se vérifie par oui ou non.
- [ ] Dans la colonne de droite : **Labels** `bug`, **Milestone** « Retours du client · séance 3 », **Assignees** : un membre du binôme suivant (le binôme 8 confie au binôme 1). Puis **Create**.
- [ ] Ouvrez le ticket que le binôme précédent vous a confié, et reproduisez le bug **sans poser de question à l'oral**. Bloqué ? Écrivez dans un commentaire du ticket ce qui manque : l'auteur complète.

### 3 · Une branche pour corriger (sur github.com)

- [ ] **L'essai** : ouvrez le README du dépôt, cliquez sur le crayon, puis sur **Commit changes**. GitHub refuse d'enregistrer dans `main` : c'est voulu, `main` est protégée. Annulez.
- [ ] **Créez votre branche** : sur la page du dépôt, cliquez sur le menu `main` (au-dessus de la liste des fichiers), tapez le numéro du ticket puis deux mots, sans espace ni accent (par exemple `2-horaires-illisibles`), puis **Create branch … from main**.
- [ ] **Vérifiez où vous êtes** : le menu doit afficher le nom de votre branche, pas `main`.
- [ ] **Trouvez le fichier** : prédisez d'abord lequel règle votre problème (tout est dans `theme/festival-child/`), puis ouvrez-le, dans votre branche.
- [ ] **Demandez à Copilot** : icône Copilot en haut à droite de la page du fichier, puis :

  ```
  Voici un ticket de bug :
  [collez le texte du ticket]
  Quelle ligne de ce fichier faut-il changer pour le corriger ?
  Donne-moi la ligne corrigée et explique en une phrase.
  ```

  Lisez l'explication : vous devez pouvoir la redire.
- [ ] **Modifiez avec le crayon** (votre branche affichée dans le menu, pas `main`) : remplacez la ligne par celle de Copilot.
- [ ] **Commit changes…** : un message qui dit ce qui change et le numéro du ticket, par exemple `Corrige les horaires illisibles (#2)`. Choisissez l'option qui porte le nom de **votre branche**, puis **Commit changes**.

### 4 · La pull request

- [ ] Juste après votre commit, un bandeau jaune propose **Compare & pull request** : cliquez sur le bouton vert. La pull request va de votre branche vers `main`.
- [ ] Remplissez le modèle :
  - **Ticket traité** : `Closes #2` (avec votre numéro). Gardez le mot anglais : c'est lui qui fermera le ticket à la fusion.
  - **Ce qui change** : le fichier, et deux phrases que vous savez redire.
  - **Comment tester** : les étapes du ticket, reprises telles quelles.
  - **Vérifications faites** : seulement celles que vous avez vraiment faites.
- [ ] **Reviewers** (colonne de droite) : l'auteur du ticket. Puis **Create pull request**.
- [ ] Ouvrez le ticket : il affiche maintenant la pull request qui le corrige.

### 5 · Relire avant de fusionner

Vous relisez la correction **de votre propre ticket** : vous savez ce que vous attendiez.

- [ ] **Quels fichiers ont changé ?** Onglet **Files changed** : combien de fichiers, tous dans le thème, une ligne que personne n'a demandée ?
- [ ] **Le bug est-il corrigé ?** Bouton **Preview** dans la pull request (le site avec la correction, une vingtaine de secondes), puis refaites les étapes du ticket, sur téléphone.
- [ ] **Rien d'autre n'est cassé ?** Autres pages, téléphone, clavier (Tab).
- [ ] **Review changes** (bouton vert, en haut à droite de Files changed) :
  - **Approve** si tout est vérifié : cochez bien **Approve** (pas « Comment »), puis **Submit review**. Un « Comment » ne débloque pas la fusion ;
  - **Request changes** sinon, en trois temps : « J'ai fait : … J'ai vu : … J'attendais : … ». Le correcteur redemande à Copilot sur la même branche, fait un nouveau commit : la pull request se met à jour.
- [ ] Une fois la pull request approuvée, **le correcteur** descend tout en bas de l'onglet **Conversation** de la pull request, clique sur **Merge pull request**, puis **Confirm merge**. Le ticket se ferme tout seul, le jalon avance.
- [ ] Rouvrez **Voir le site** : la correction est en ligne.

### 6 · Avant de partir

- [ ] Dans votre `journal-vibe-coding`, **Add file › Create new file**, nom `seance-3.md` :

  ```markdown
  # Séance 3 · Tickets et collaboration

  1. Ce que j'ai dû ajouter au message du client pour qu'on reproduise le bug :
  2. Pendant la correction, où était ma modification ? Et maintenant ?
  3. Comment GitHub a su qu'il fallait fermer le ticket :
  4. Dans ma revue, ce que j'ai vérifié, et comment :
  5. Dans une équipe web, qui écrit les tickets, qui les corrige, qui les relit ?
  ```

  Commit : « Ajoute mes notes de la séance 3 », puis ajoutez `- [Séance 3](seance-3.md)` au sommaire du README.

---

## Séance 2 · Structurer et spécifier

> « Pourquoi l'IA a tout cassé au troisième prompt ? »

### 0 · Tout de suite : relancez votre codespace

- [ ] Allez sur https://github.com/codespaces et cliquez sur celui de `vibe-coding-starter` (pas « New codespace »).
- [ ] Laissez l'onglet ouvert : il met 5 à 15 minutes à démarrer. On s'en sert à l'étape 2.
- [ ] Codespace supprimé ? Depuis **votre** dépôt `vibe-coding-starter` : Code › Codespaces › Create codespace on main.

### 1 · Markdown et commits, dans votre journal de bord (sur github.com)

Un dépôt personnel où vous noterez, après chaque séance, ce que vous avez appris. Exemple complet : https://github.com/MediaDesignLab-EDNA/journal-exemple

**Créer le dépôt**

- [ ] https://github.com/new : Repository name `journal-vibe-coding`, Choose visibility **Public**, **Add README : On**, puis **Create repository** en bas de la page.

**Modifier le README** : sur la page du dépôt, cliquez sur le crayon en haut à droite du README. **Edit** pour écrire, **Preview** pour voir le rendu. Puis **Commit changes…**, remplacez « Update README.md » par votre message, et **Commit changes**. GitHub affiche alors le fichier.

- [ ] Effacez tout, puis écrivez (avec vos mots) :

  ```
  Journal de bord
  Je suis Camille, en 2e année UX UI.
  Ici, je note ce que j'apprends en vibe coding.
  ```

  Commit : « Écrit une première version du journal ». Regardez : les trois lignes sont collées.

- [ ] Remplacez par :

  ```markdown
  # Journal de bord

  Je suis Camille, en 2e année UX UI.

  Ici, je note ce que j'apprends en vibe coding.

  ## Qui je suis

  Étudiante en design, j'aime les interfaces sobres.
  ```

  Commit : « Ajoute des titres ».

- [ ] Ajoutez à la fin :

  ```markdown
  ## Ce que j'apprends

  - **Git** : garder l'historique de mon projet
  - **GitHub** : le partager en ligne
  - *Markdown* : écrire du texte mis en forme
  ```

  Commit : « Ajoute ce que j'apprends ».

- [ ] Ajoutez à la fin, avec votre pseudo :

  ```markdown
  ## Ma page

  [Voir ma page en ligne](https://VOTRE-PSEUDO.github.io/vibe-coding-starter/)
  ```

  Commit : « Ajoute un lien vers ma page ».

| Vous tapez | GitHub affiche |
| --- | --- |
| `# Titre` | un grand titre |
| `## Sous-titre` | un sous-titre |
| une ligne vide | un nouveau paragraphe |
| `- élément` | une puce de liste |
| `**gras**`, `*italique*` | du gras, de l'italique |
| `[texte](adresse)` | un lien |

**Un deuxième fichier, et un lien vers lui**

- [ ] **Add file › Create new file**, nom `seance-1.md` :

  ```markdown
  # Séance 1 · 4 novembre

  **Fait** : mon compte GitHub, ma première page en ligne.

  **Pas compris** : à quoi sert Sync.

  **Ma question** : où vont mes commits ?
  ```

  Commit : « Ajoute mes notes de la séance 1 ».

- [ ] Dans le README, ajoutez :

  ```markdown
  ## Sommaire

  - [Séance 1](seance-1.md)
  ```

  Commit : « Ajoute un sommaire ».

**L'historique**

- [ ] Sur la page du dépôt, cliquez sur l'horloge à droite du dernier commit : c'est l'historique. Ouvrez un commit : en vert les lignes ajoutées, en rouge les lignes retirées.
- [ ] Défi : retrouvez votre README tel qu'il était après votre premier commit (bouton `<>` dans l'historique, ou **Browse files** sur la page d'un commit).

### 2 · Revenir en arrière (sur github.com, dans votre journal)

- [ ] **L'accident** : crayon du README, supprimez les sections « Qui je suis » et « Ce que j'apprends ». Commit : « Oups ».
- [ ] Sur la page du README, cliquez sur l'horloge **History** (à droite du dernier commit).
- [ ] Repérez le commit juste avant « Oups », puis cliquez sur son icône **View code at this point**.
- [ ] Vous voyez le README d'avant l'accident (en haut à gauche, le numéro du commit remplace « main »). Cliquez sur l'icône **Copy raw file**.
- [ ] Revenez à la page du dépôt (« main »), crayon du README, tout sélectionner (Cmd+A sur Mac, Ctrl+A sur PC), coller (Cmd+V ou Ctrl+V).
- [ ] Commit : « Restaure le README d'avant l'accident ».
- [ ] Ouvrez l'historique : « Oups » y est toujours. Rien n'a été effacé, une version a été ajoutée.

### 3 · Donner des règles à l'IA : AGENTS.md et DESIGN.md (dans le codespace)

Une IA ne se souvient de rien d'une conversation à l'autre, et la même demande peut donner des résultats différents. Le fichier `AGENTS.md`, écrit en Markdown à la racine de votre projet, contient des règles que Copilot relit avant chaque réponse.

**L'expérience, en binôme** : l'ordinateur **A** reçoit une charte, l'ordinateur **B** garde le fichier de départ.

- [ ] **Sur A, ensemble** : dans le codespace, explorateur à gauche, ouvrez `AGENTS.md` et ajoutez à la fin, en l'adaptant à l'interface que vous avez apportée :

  ```markdown
  ## Ma charte
  - Couleurs : #002B3B pour le texte, #B7FF6A pour les accents, #FFFFFF pour le fond.
  - Police : « Space Grotesk » de Google Fonts.
  - Ton : tutoiement, phrases courtes.
  - Texte : jamais moins de 16 px.
  - Titres de section en capitales.
  - Pas d'emoji.
  - Notre règle : …
  ```

  L'enregistrement est automatique. Puis **Source Control** › Commit « Ajoute nos règles » › **Sync Changes**.

- [ ] **Sur A** : ouvrez une nouvelle conversation (bouton **+** du chat), demandez « Ajoute une section À propos avec trois phrases sur moi. », puis dépliez **References** sous la réponse : `AGENTS.md` doit apparaître.
- [ ] **Sur A, puis sur B**, une nouvelle conversation pour chaque demande :
  - « Ajoute une section À propos avec trois phrases sur moi. »
  - « Ajoute un formulaire de contact. »
  - « Ajoute un pied de page avec mes réseaux sociaux. »
- [ ] Comparez les deux pages sur vos téléphones : mêmes couleurs ? une seule police ? même ton ? titres de même forme ? des ajouts non demandés ?

**AGENTS.md ou DESIGN.md ?** `AGENTS.md` dit à l'IA **comment travailler** ; Copilot le lit automatiquement. `DESIGN.md` dit **à quoi le projet doit ressembler** (couleurs, polices, composants, ton) ; c'est un format proposé par Google, encore en version alpha ([spécification](https://github.com/google-labs-code/design.md)). Il n'est pas lu automatiquement : `AGENTS.md` doit y renvoyer.

- [ ] **Sur A** : explorateur du codespace, clic droit dans la zone vide › **New File…** › `DESIGN.md` (à la racine, à côté d'`AGENTS.md`). Copiez-y ce modèle, avec les valeurs de votre charte :

  ```markdown
  # Design de ma page

  ## Couleurs
  - Texte : #002B3B
  - Accent (boutons, liens) : #B7FF6A
  - Fond : #FFFFFF

  ## Typographie
  - Police : « Space Grotesk »
  - Taille minimale : 16 px
  - Titres de section en capitales

  ## Composants
  - Boutons : fond accent, coins arrondis de 8 px

  ## Ton
  - Tutoiement, phrases courtes, pas d'emoji
  ```

- [ ] Dans `AGENTS.md`, supprimez la section « Ma charte » et ajoutez à la place :

  ```markdown
  ## Apparence
  - Pour l'apparence, suis le fichier DESIGN.md.
  ```

- [ ] **Source Control** › Commit « Range la charte dans DESIGN.md » › **Sync Changes**.
- [ ] Nouvelle conversation (+), demandez « Ajoute un bouton “Me contacter” sous mon nom. », puis dépliez **References** : `AGENTS.md` et `DESIGN.md` doivent apparaître. Si `DESIGN.md` manque, refaites la demande en ajoutant `#DESIGN.md` à la fin.

### 4 · Une demande qu'on peut vérifier

On ne parle pas ici de tests unitaires (du code qui vérifie du code, le travail des développeurs). On fait une **recette** : une personne vérifie, à la main, que le résultat correspond à la demande. Les conditions à vérifier s'appellent des **critères d'acceptation**. Un bon critère, c'est une action et ce qu'on doit voir : votre binôme peut le vérifier sans vous poser de question.

- [ ] Commit, puis demandez « Fais un joli menu. » Votre binôme : « C'est fini ? C'est réussi ? »
- [ ] **Discard All Changes** (Source Control › survolez « Changes » › flèche arrondie) : retour au commit.
- [ ] Créez `demandes.md` et écrivez la même demande avec trois critères « quand… → je vois… », par exemple :

  ```markdown
  Ajoute un menu en haut de la page, vers mes projets et mon contact.
  C'est réussi si :
  - quand j'ouvre la page sur mon téléphone → je vois le menu sur une ligne, sans défiler de côté ;
  - quand je touche « Projets » → je vois la page descendre jusqu'à mes projets ;
  - quand j'appuie sur Tab, sur ordinateur → je vois chaque lien du menu entouré d'un contour.
  ```

- [ ] Votre binôme relit : peut-il vérifier chaque critère sans vous poser de question ?
- [ ] Donnez la demande et ses critères à Copilot. Commit, Sync.
- [ ] Votre binôme fait la recette sur son téléphone et note ✓ ou ✗ sous chaque critère. Un ✗ devient une nouvelle demande.

### Ce qu'on a construit : le harnais de votre projet

| Fichier | Pour qui | Son rôle |
| --- | --- | --- |
| Le dossier Git (`.git/`) | Vous | Garde chaque version ; permet de revenir en arrière |
| `README.md` | Les humains | Ce que fait le projet, comment le voir |
| `AGENTS.md` | L'IA | Comment travailler ; lu à chaque conversation ; renvoie vers `DESIGN.md` |
| `DESIGN.md` | L'IA et les designers | À quoi le projet doit ressembler |
| `index.html`, `css/`, `js/` | Le navigateur | Le code, écrit par l'IA, vérifié avec vos critères |

### 5 · Avant de partir

- [ ] Dans votre journal de bord : **Add file › Create new file** › `seance-2.md`, et répondez aux quatre questions projetées :

  ```markdown
  # Séance 2 · 10 novembre

  1. Comment je retrouve ce que disait un fichier il y a trois commits :
  2. Comment je répare mon README abîmé, sur github.com :
  3. Ce qui va dans AGENTS.md, et dans DESIGN.md (un exemple chacun) :
  4. Un critère d'acceptation pour « fais un joli menu » :
  ```

  Commit : « Ajoute mes notes de la séance 2 ». Ajoutez aussi `[Séance 2](seance-2.md)` au sommaire du README.
- [ ] **Arrêtez votre codespace** : https://github.com/codespaces › … › Stop codespace.

---

## Séance 1 · Votre environnement et votre première page en ligne

### Avant de commencer

- [ ] Un ordinateur, chargé.
- [ ] Votre téléphone.
- [ ] L'accès à votre boîte mail de l'école.
- [ ] Une photo ou un PDF de votre **certificat de scolarité 2026-2027** (ou de votre carte étudiante).

### 1 · Où en êtes-vous ? (questionnaire anonyme, 10 min)

- [ ] Groupe A : https://forms.gle/bLpL99tN6BBgQgXe9
- [ ] Groupe B : https://forms.gle/UmNX8PGdJBSnnHWy7

### 2 · Créer votre compte GitHub

- [ ] Allez sur https://github.com/signup
- [ ] Email : **l'adresse de l'école**.
- [ ] Username : un pseudo que vous assumerez sur un CV (par exemple `prenom-nom`). Il apparaîtra dans l'adresse de vos sites.
- [ ] Recopiez le code reçu par mail.

### 3 · Sécuriser le compte (double authentification)

- [ ] Installez une appli d'authentification sur votre téléphone : **Google Authenticator** ou **Microsoft Authenticator** (gratuites, App Store ou Google Play).
- [ ] Sur GitHub : https://github.com/settings/security › **Enable two-factor authentication**.
- [ ] Scannez le QR code avec l'appli, recopiez le code à six chiffres.
- [ ] **Téléchargez les codes de secours** et rangez-les dans un gestionnaire de mots de passe (Bitwarden, 1Password, Mots de passe d'Apple, gestionnaire de Chrome). Téléphone perdu sans codes de secours = compte perdu.

### 4 · Demander l'offre étudiante GitHub Education

- [ ] Allez sur https://github.com/education/students › **Rejoindre GitHub Education**.
- [ ] Statut : étudiant·e. École : L'École de design Nantes Atlantique.
- [ ] Envoyez une photo nette de votre certificat de scolarité.
- [ ] La validation prend de quelques heures à quelques jours. Vous recevrez un mail.

### 5 · Copilot

- [ ] Aujourd'hui : **Copilot Free** fonctionne tout de suite, rien à faire.
- [ ] Quand l'offre étudiante est validée : https://github.com/settings/copilot › activez **Copilot Student**. **Ne payez rien** : si on vous demande une carte bancaire, vous êtes au mauvais endroit.

### 6 · Rejoindre l'organisation du Media Design lab

- [ ] Allez sur https://github.com/MediaDesignLab-EDNA/vibe-coding-inscriptions/issues/new/choose › **Je rejoins le cours**.
- [ ] Choisissez votre groupe, tapez le **code donné en cours**, puis **Submit new issue**.
- [ ] Dans votre boîte mail, ouvrez l'invitation de GitHub et cliquez sur **Join**.

### 7 · Copier le modèle de projet dans votre espace

- [ ] Allez sur https://github.com/MediaDesignLab-EDNA/vibe-coding-starter
- [ ] **Use this template › Create a new repository**.
- [ ] Owner : **votre compte** (pas l'organisation). Nom : `vibe-coding-starter`. Visibilité : **Public**.
- [ ] **Create repository**.

> Si VS Code vous propose plus tard « Publish » ou « Create a fork » : vous avez ouvert le codespace sur le modèle et non sur votre copie. Acceptez, choisissez votre compte et « public repository ».

### 8 · Ouvrir votre codespace

- [ ] Dans **votre** dépôt (`github.com/votre-pseudo/vibe-coding-starter`) : **Code › Codespaces › Create codespace on main**.
- [ ] Repérez les zones de l'éditeur : explorateur (fichiers), éditeur, terminal, panneau Copilot.

### 9 · Faire générer votre page par l'IA

- [ ] Dans le panneau Copilot, demandez par exemple :

  > Crée une page de présentation pour une étudiante en design : son nom, une phrase sur ce qu'elle fait, un bouton qui affiche trois de ses projets. Sépare le HTML, le CSS et le JavaScript dans trois fichiers. Explique-moi ensuite le rôle de chaque fichier, en deux phrases maximum.

- [ ] Remplacez par votre nom et vos projets.
- [ ] Voir le résultat : clic droit sur `index.html` › **Show Preview**. Si rien ne s'affiche : dans le terminal, `python3 -m http.server 8000`, puis onglet **Ports** › icône globe.

### 10 · Enregistrer (commit) et envoyer sur GitHub

- [ ] Onglet **Source Control** (barre de gauche) : écrivez un message clair, par exemple « Ajoute ma page de présentation ».
- [ ] **Commit**, puis **Sync Changes**.
- [ ] Vérifiez sur github.com que votre commit apparaît dans votre dépôt.

### 11 · Mettre votre page en ligne avec GitHub Pages

- [ ] Dans votre dépôt sur github.com : **Settings › Pages**.
- [ ] Source : **Deploy from a branch**. Branch : **main**, **/ (root)**, puis **Save**.
- [ ] Attendez 1 à 2 minutes, rechargez : « Your site is live at… ».
- [ ] Votre page est à l'adresse `https://votre-pseudo.github.io/vibe-coding-starter/`. **Ouvrez-la sur votre téléphone.**
- [ ] À chaque nouveau commit envoyé (Sync), le site se met à jour en une minute environ (onglet **Actions** pour suivre).

> Votre dépôt est public : jamais de mot de passe, de clé d'API, d'adresse ou de numéro de téléphone dans le code, ni dans l'historique.

### 12 · Avant de partir

- [ ] Répondez aux trois questions de fin de séance.
- [ ] **Arrêtez votre codespace** : https://github.com/codespaces › … › Stop codespace (il consomme votre quota gratuit).

### Bon à savoir (facultatif)

- Gemini : un an de Google AI Plus offert aux étudiants, à activer avant le 31 décembre 2026 : https://gemini.google/fr/students/ — une carte bancaire est demandée et l'abonnement devient payant (4,99 €/mois) après 12 mois si vous ne résiliez pas. Mettez un rappel.

---

## En cas de problème

| Problème | Que faire |
| --- | --- |
| Pas de mail de GitHub | Regardez dans les spams. Vérifiez l'adresse dans Settings › Emails. |
| L'offre étudiante est refusée | Photo plus nette, document daté de cette année, nom complet sur votre profil GitHub. Redemandez. |
| Le ticket d'inscription dit « code incorrect » | Vérifiez le code et le groupe, ouvrez un nouveau ticket. |
| Settings › Pages dit « Upgrade or make this repository public » | Votre dépôt est privé : Settings › General › Danger Zone › Change visibility › Public. |
| L'aperçu ne s'affiche pas | Plan B du point 9 (terminal, puis onglet Ports). |
| Le site en ligne ne change pas | Avez-vous fait Commit **et** Sync ? Regardez l'onglet Actions, attendez une minute, rechargez. |
| Copilot dit que la limite est atteinte | Activez Copilot Student si votre offre est validée. Sinon, continuez sur le codespace de votre binôme, ou utilisez un chat gratuit et collez le code dans le bon fichier. |
| Je ne retrouve pas mon codespace | https://github.com/codespaces : la liste de vos codespaces. S'il a été supprimé, recréez-le depuis **votre** dépôt (Code › Codespaces). |
| Le codespace charge encore | Suivez sur l'écran de votre binôme, puis rattrapez. |
| « References » n'affiche pas AGENTS.md | Vérifiez que le fichier s'appelle exactement `AGENTS.md`, à la racine du projet, puis ouvrez une nouvelle conversation (+). |
| « Copy raw file » ne colle rien | Ouvrez l'onglet **Code** de la version d'avant, sélectionnez tout le texte à la main, copiez, puis collez. |
| Je ne trouve pas le bug | Relisez le message du client : il dit où regarder. Essayez sur téléphone **et** sur ordinateur, page par page. Toujours rien ? Appelez l'enseignant. |
| GitHub refuse d'enregistrer et propose une nouvelle branche | Vous êtes sur `main`, qui est protégée : c'est voulu. Annulez, puis passez sur votre branche (menu au-dessus des fichiers). |
| « Voir le site » ou « Preview » reste sur « Preparing WordPress » | Attendez 30 secondes. Sinon, rechargez la page, ou ouvrez le site sur l'ordinateur. |
| Ce que j'ai changé dans Playground a disparu | Normal : chaque ouverture recrée le site à partir du dépôt. On corrige dans le dépôt. |
| « Review required » ou « Merging is blocked » | La pull request attend la relecture de l'auteur du ticket. |
| Pas de bouton « Merge pull request » | Il manque un **Approve** de l'auteur du ticket (un « Comment » ne compte pas). Le bouton est tout en bas de l'onglet **Conversation**. |
| Je ne peux pas approuver | On n'approuve pas sa propre pull request : c'est l'auteur du ticket qui approuve. |
| Le ticket ne s'est pas fermé à la fusion | Vérifiez que la pull request dit `Closes #numéro` (le mot anglais). Sinon, fermez le ticket à la main. |
| « This branch has conflicts » | Appelez l'enseignant. |
| Je ne peux pas me connecter à l'administration du site | Vérifiez l'adresse (elle finit par `/wp-admin`) et la carte de votre binôme. Toujours bloqué ? Appelez l'enseignant. |
| « … est en train de modifier cette page » | Un autre binôme a ouvert la page : ne prenez pas la main, fermez-la. |
| La version en bas du site ne change pas | Attendez la coche verte dans l'onglet Actions, puis rechargez (Cmd ou Ctrl + Maj + R). |
| Croix rouge dans l'onglet Actions | Le site garde la version d'avant. Cliquez sur l'étape en rouge, lisez le message, prévenez l'enseignant. |
| `git` n'est pas reconnu, ou l'installation n'est pas finie | Écrivez `seance-4.md` sur github.com (Add file › Create new file), comme en séance 3. Vous clonerez en séance 5. |
| « Permission denied (publickey) » | La clé donnée à GitHub n'est pas la bonne : réaffichez la clé avec `.pub` et redonnez-la. |
| « Key is invalid », dans GitHub | Vous avez collé la clé privée, ou une ligne coupée : recopiez toute la ligne `ssh-ed25519…`. |
| « ssh-keygen n'est pas reconnu » (PC) | Ouvrez un codespace depuis votre dépôt personnel : les mêmes commandes y marchent. |
| Le test SSH ou le clone reste bloqué, sans réponse | Le réseau bloque le port 22. Test : `ssh -T -p 443 git@ssh.github.com`. Pour le journal, écrivez `seance-4.md` sur github.com. |
| « Please tell me who you are » au moment du commit | Faites les deux lignes `git config` (point 5), puis recommencez le commit. |
