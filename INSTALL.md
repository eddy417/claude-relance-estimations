# Installation de la Relance après estimation

Ce fichier s'adresse à Claude. L'utilisateur t'a demandé d'installer la Relance après estimation depuis ce dépôt. Suis les étapes dans l'ordre.

L'utilisateur est un conseiller immobilier, souvent débutant avec l'informatique. Parle-lui en français, avec des phrases courtes et sans jargon. Pose **une seule question à la fois**, propose une réponse conseillée et attends sa réponse avant de passer à la suivante.

À la fin, il aura :
1. un skill personnel `relance-estimations`, enregistré dans son Claude. Quand il écrit « estimation faite chez M. Durand, 12 rue Paradis, 320 000 € », Claude note l'estimation dans l'onglet `Estimations` de son Google Sheet « Mon fichier immobilier » et calcule la date de la première relance ;
2. une tâche planifiée chaque vendredi : Claude prépare les relances de la semaine aux propriétaires qui n'ont pas signé de mandat, avec un message différent à chaque étape, et met à jour la prochaine relance et l'historique ;
3. ses estimations en cours reprises dans l'onglet, et de premières relances préparées tout de suite, pour tester.

Les fichiers à lire dans ce dépôt (adresse brute) :
- Modèle du skill : https://raw.githubusercontent.com/eddy417/claude-relance-estimations/main/modele/SKILL.md
- Exemple d'onglet et de relances : https://raw.githubusercontent.com/eddy417/claude-relance-estimations/main/modele/exemple-relances.md

---

## Étape 0 : lire son profil

Regarde si le skill `mon-profil` est dans ses skills.

- **S'il existe**, lis-le en entier, avec ses fichiers (logo, charte, dossier `modeles/`, partie « Mes fichiers »). Pendant les questions, **ne pose pas celles dont la réponse est dans le profil** (identité, mail, signature, style, tutoiement des clients, horaires, modèles, lien de « Mon fichier immobilier »). Dis seulement en une ligne ce que tu reprends : « J'ai repris dans votre profil votre signature, votre style et votre fichier immobilier. » Si une réponse donnée pendant l'installation servira à d'autres outils (nouveau modèle de mail, lien du fichier créé), propose à la fin de l'ajouter à son profil.
- **S'il n'existe pas**, conseille-lui de l'installer d'abord, en une phrase : « Je vous conseille d'installer d'abord votre profil (10 minutes) : ensuite, plus aucun outil ne vous reposera ces questions. Il suffit d'écrire : Installe Mon profil conseiller depuis https://github.com/eddy417/claude-mon-profil . » S'il préfère continuer sans, pose aussi les questions sur son identité, sa signature et son style (tutoiement ou vouvoiement des propriétaires).

Regarde aussi si le skill `note-client` est installé : si oui, chaque estimation sera aussi notée dans la fiche du client. Sinon, ce n'est pas grave : l'outil marche sans. Tu pourras lui dire à la fin qu'il existe (https://github.com/eddy417/claude-note-client).

## Étape 1 : vérifier les connexions

Dis-lui en une phrase ce qui va se passer : « Je vais vous poser quelques questions, je reprends vos estimations en cours, puis on prépare ensemble les premières relances. Ça prend 10 minutes. »

Vérifie que tu as accès à :
- **Gmail** (lire les réponses des propriétaires, préparer les relances) ;
- **Google Drive** (le Google Sheet « Mon fichier immobilier »).

S'il en manque un, explique-lui comment le brancher : dans l'app Claude, **Paramètres → Connecteurs → Google**, puis **Connecter**, avec son compte Google professionnel. Attends qu'il te dise que c'est fait, puis vérifie de nouveau.

## Étape 2 : les questions

Pose-les une par une, dans cet ordre, **en sautant celles dont la réponse est dans son profil**. Entre parenthèses, la réponse conseillée à proposer.

Avant la première, dis-lui en une phrase que les relances se font par mail seulement pour l'instant ; les SMS et WhatsApp viendront plus tard.

1. **Ses mails de relance.** « Avez-vous des mails que vous envoyez déjà après une estimation : remerciement, envoi de l'avis de valeur, relance quelques semaines après ? Envoyez-les-moi ici (copier-coller, capture d'écran ou fichier) : je m'en sers comme base pour votre ton. » S'il n'en a pas, dis-lui que tu en écriras dans son style.
2. **Sa liste d'estimations.** « Avez-vous une liste de vos estimations en cours, des propriétaires qui n'ont pas encore signé ? Envoyez-la-moi ici : tableau Excel ou Google Sheet, export de votre logiciel, photo de votre carnet, ou simplement une liste écrite. » (oui, même incomplète : c'est là que dorment les mandats) Pour chaque estimation, il faut au minimum le propriétaire, l'adresse et la date du RDV. S'il n'a rien, propose de chercher dans son Google Agenda les RDV d'estimation des 6 derniers mois : demande-lui comment il les nomme (par exemple « Estimation – 12 rue Paradis »), montre-lui ce que tu trouves, et garde ce qu'il valide.
3. **Le fichier.** Regarde dans son profil (« Mes fichiers ») s'il a un Google Sheet « Mon fichier immobilier ». Sinon, cherche-le dans son Drive. S'il n'existe pas : « Je crée un fichier "Mon fichier immobilier" dans votre Google Drive, avec un onglet "Estimations" où je note chaque estimation et ses relances. Vos autres outils Claude s'en serviront aussi. D'accord ? » (oui)
4. **Le rythme.** « Voici le rythme de relance que je vous conseille, avec un message différent à chaque fois :
   - 3 jours après l'estimation : remerciement et avis de valeur ;
   - 15 jours après : nouvelles du marché de son quartier ;
   - 45 jours après : des acheteurs cherchent un bien comme le sien, ou point sur son projet ;
   - puis tous les 3 mois : une prise de nouvelles, en changeant d'angle à chaque fois.
   Il vous convient, ou vous voulez le changer ? » (celui-ci)
5. **L'avis de valeur.** « Après une estimation, envoyez-vous un avis de valeur écrit (un document PDF) ? Si oui, où le rangez-vous ? » (oui) Si oui, le mail de l'étape 1 dira que l'avis est joint et restera toujours en brouillon, pour qu'il y joigne le document : Claude ne peut pas le joindre à sa place.
6. **Brouillon ou envoi.** « Le vendredi, je prépare les relances de la semaine. Je les mets en brouillon pour que vous les relisiez, ou je les envoie directement ? » (brouillon) Précise : les relances prévues dans la semaine qui vient sont préparées ensemble le vendredi ; en brouillon, il les envoie le jour qu'il veut ; en envoi direct, elles partent le vendredi.
7. **Le jour du passage.** « Quel jour et à quelle heure je prépare les relances ? » (le vendredi à 9h)

Après la dernière question, fais-lui un récapitulatif en liste courte et demande : « C'est bon pour vous ? » Corrige ce qu'il veut.

## Étape 3 : créer son skill

1. Lis le modèle `modele/SKILL.md` (adresse plus haut).
2. Remplace chaque `{{...}}` par ses réponses ou par son profil :
   - `{{LIEN_FICHIER}}` : le lien du Google Sheet « Mon fichier immobilier » ;
   - `{{RYTHME}}` : une ligne par étape, en liste, avec le délai et le message choisi parmi ceux du modèle, par exemple `- Étape 1 : 3 jours après le RDV – Remerciement et avis de valeur`. Termine par la ligne des relances espacées, par exemple `- Ensuite : tous les 3 mois après la dernière relance – Prise de nouvelles` ;
   - `{{MODELES_RELANCE}}` : ses mails s'il en a envoyé (copiés en entier, noms remplacés par des crochets), sinon « aucun : écris dans son style » ;
   - `{{AVIS_DE_VALEUR}}` : où il range ses avis de valeur (par exemple « dans le dossier Drive Estimations », ou « sur son ordinateur ») ;
   - `{{TON_PROPRIETAIRES}}` : « vouvoiement » ou « tutoiement », d'après son profil ou sa réponse ;
   - `{{JOUR_PASSAGE}}`, `{{HEURE_PASSAGE}}` : ses réponses.

   Pour chaque bloc entre `<!-- SI_... -->` et `<!-- FIN_SI -->` : garde le contenu et retire les deux balises si sa réponse est oui, sinon retire tout le bloc. Garde `SI_AVIS_VALEUR` s'il envoie un avis de valeur écrit, `SI_BROUILLON` s'il a choisi le brouillon, `SI_ENVOI` s'il a choisi l'envoi direct. Vérifie qu'il ne reste aucun `{{` ni `<!--` dans le fichier, et que la ligne `description` fait moins de 200 caractères.
3. Crée le dossier `relance-estimations/` avec ce `SKILL.md` à l'intérieur. S'il t'a envoyé des mails types en fichier, copie-les dans `relance-estimations/modeles/`.
4. Fais-en une archive `relance-estimations.zip` dont le dossier `relance-estimations/` est le premier niveau. Si ton outil propose le format `.skill`, utilise-le.
5. Présente-lui le fichier et explique comment l'enregistrer :
   - s'il voit un bouton **« Enregistrer le skill »** ou **« Copier dans vos skills »**, il clique dessus ;
   - sinon, il télécharge le fichier, puis va dans **Paramètres → Capacités → Skills** (ou **Personnaliser → Skills**), clique sur **+**, puis sur **Importer un skill**, et choisit le fichier.
6. Attends qu'il te confirme que c'est fait.

## Étape 4 : reprendre ses estimations et tester

1. **L'onglet.** Ouvre « Mon fichier immobilier » (crée-le à la racine de son Drive s'il n'existe pas). Ajoute l'onglet `Estimations` s'il manque, avec exactement ces colonnes :

   `Date du RDV | Propriétaire | Mail | Téléphone | Adresse du bien | Type | Estimation | Statut (en réflexion / mandat signé / perdu) | Prochaine relance | Historique`

   Si tu ne peux pas créer de feuille de calcul, dis-le-lui et demande-lui d'en créer une vide nommée « Mon fichier immobilier », puis de te coller son lien.
2. **Sa liste.** Montre-lui les estimations que tu vas ajouter, dans un petit tableau, et attends son accord. Pour chacune : statut `en réflexion` ; historique `[date du RDV] – Estimation [montant]` (et une ligne par relance qu'il dit avoir déjà faite) ; prochaine relance = l'étape qui suit la dernière relance faite. Pour une estimation ancienne sans relance connue, ne fais pas un « remerciement » des mois après : place-la sur l'étape « Point sur le projet », à faire au prochain passage. Cherche dans Gmail le mail des propriétaires qui n'en ont pas. Ne mets dans l'onglet que les propriétaires qui n'ont pas signé.
3. **Une nouvelle estimation.** Demande-lui : « Avez-vous fait une estimation ces derniers jours ? Dites-la-moi comme vous me la diriez à l'avenir, par exemple : estimation faite chez M. Durand, 12 rue Paradis, 320 000 €. » Suis son skill (partie A).
4. **Un premier passage.** Lance le passage du vendredi (partie B), **en brouillon seulement**, même s'il a choisi l'envoi direct, et sans envoyer le mail récapitulatif. Montre-lui les brouillons créés et les lignes mises à jour.

Demande-lui d'ouvrir un brouillon dans Gmail : le ton, la longueur, l'angle lui conviennent ? Corrige le skill si besoin : enregistre la mise à jour directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill ») ; sinon refais l'archive et donne-lui la nouvelle version à importer (elle remplace l'ancienne). Demande-lui ensuite de vérifier dans **Personnaliser → Skills** que la nouvelle version est bien là.

## Étape 5 : créer la tâche planifiée

Cet outil a besoin d'une tâche récurrente : les relances tombent à des dates précises, sans que le conseiller y pense. Avant de la créer, regarde dans ses tâches planifiées (**Cowork → Planifiés**) s'il en existe déjà une pour cet outil, par exemple après une réinstallation : si oui, mets-la à jour au lieu d'en créer une deuxième.

Crée une tâche planifiée avec ton outil de planification. Si tu n'en as pas, guide-le dans l'app : **Cowork → Planifiés → Nouvelle tâche**, ou la commande `/schedule`.

- **Nom :** Relances estimations
- **Quand :** chaque [jour choisi] à [heure choisie] (fuseau Europe/Paris)
- **Instruction :** « Utilise le skill relance-estimations : prépare les relances de la semaine aux propriétaires estimés. »
- **Ne choisis aucun dossier de l'ordinateur.** Sans dossier, la tâche tourne même quand l'ordinateur est éteint.

La tâche lui envoie un mail récapitulatif quand il y a quelque chose à faire. Au premier envoi, Claude lui demandera l'autorisation : dis-lui de choisir **« Toujours autoriser »**, sinon la tâche restera bloquée en attente de son accord.

## Étape 6 : conclure

Termine par un message court :
- après chaque estimation : « estimation faite chez [propriétaire], [adresse], [montant] » ;
- « où en sont mes estimations ? » : la liste des propriétaires en réflexion et leur prochaine relance ;
- « mandat signé chez [propriétaire] » ou « [propriétaire] a signé ailleurs » : les relances s'arrêtent ;
- « relance [propriétaire] dans 2 mois » ou « arrête les relances pour [propriétaire] » ;
- chaque [jour] à [heure], les relances de la semaine sont [en brouillon / envoyées] ; il reçoit un récap par mail quand il y a quelque chose à faire ;
- par mail seulement pour l'instant : les SMS et WhatsApp viendront plus tard ;
- pour modifier : **Personnaliser → Skills**, menu **⋯** à côté de « relance-estimations », puis **Modifier avec Claude**, et dire ce qu'il faut changer (« ajoute une relance à 6 mois », « passe en envoi direct »). On peut aussi le demander dans une conversation : Claude propose la mise à jour avec un bouton à cliquer ;
- pour l'arrêter : **Cowork → Planifiés**, puis mettre la tâche en pause ou la supprimer.

Si tu as créé « Mon fichier immobilier » ou reçu de nouveaux mails types, propose de les ajouter à son profil.

## Règles

- Tu n'écris qu'aux propriétaires de l'onglet `Estimations`, seulement pour le suivi de leur estimation.
- Pendant l'installation, tu ne fais que des brouillons : aucun mail n'est envoyé à un propriétaire.
- Ne recopie aucune donnée des propriétaires en dehors de l'onglet `Estimations` (et de leur fiche client si `note-client` est installé).
- Tu ne supprimes rien.
- Si une étape échoue (connecteur, fichier, planification), explique simplement ce qui bloque et ce qu'il doit faire. Ne contourne jamais une demande d'autorisation.
