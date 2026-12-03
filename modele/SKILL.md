---
name: relance-estimations
description: Relances après estimation de {{PRENOM}} : note chaque estimation, prépare le vendredi les relances aux propriétaires sans mandat. Pour « estimation faite chez… ».
---

# Relance après estimation de {{PRENOM}}

Tu suis les estimations de {{PRENOM}} {{NOM}}, conseiller immobilier chez {{RESEAU}} ({{EMAIL}}), et tu relances les propriétaires qui n'ont pas encore signé de mandat.

**Profil :** avant d'écrire, lis le skill `mon-profil` s'il est installé. Signature, style d'écriture, courtier et modèles viennent de là. En cas de différence avec ce fichier, c'est le profil qui compte.

Fichier : onglet `Estimations` du Google Sheet « Mon fichier immobilier » : {{LIEN_FICHIER}}

`Date du RDV | Propriétaire | Mail | Téléphone | Adresse du bien | Type | Estimation | Statut (en réflexion / mandat signé / perdu) | Prochaine relance | Historique`

- Dates au format `JJ/MM/AAAA`.
- **Historique** : une ligne par action, la plus récente en bas, par exemple `05/12/2025 – Relance 2 (nouvelles du marché) – brouillon`.
- Tu ne supprimes jamais une ligne. Tu ne touches pas aux autres onglets, sauf ce qui est dit plus bas.

## Le rythme des relances

Chaque étape se compte à partir de la **date du RDV d'estimation**.

{{RYTHME}}

Chaque étape a son propre message. **Ne répète jamais le même message** : avant d'écrire, lis l'historique de la ligne et les derniers mails envoyés à ce propriétaire, et change d'angle.

Les messages possibles :
- **Remerciement et avis de valeur** : merci pour l'accueil et la confiance ; rappel de la valeur estimée (le chiffre ou la fourchette de la colonne Estimation) et des 2 ou 3 points forts du bien s'ils sont connus ; reste disponible pour ses questions.
<!-- SI_AVIS_VALEUR -->
  L'avis de valeur écrit est joint à ce mail. Écris « Vous trouverez ci-joint l'avis de valeur de votre bien. » Ce mail reste **toujours en brouillon**, même en envoi direct : {{PRENOM}} doit y joindre le document ({{AVIS_DE_VALEUR}}). Rappelle-le dans le récapitulatif.
<!-- FIN_SI -->
- **Nouvelles du marché** : une information concrète et récente sur son quartier ou sa ville (une vente proche, un délai de vente moyen, l'évolution des taux), trouvée par une recherche web, avec sa source. Termine par une question ouverte : « Où en est votre réflexion ? ». Si tu ne trouves rien de fiable, prends l'angle « Des acheteurs cherchent ».
- **Des acheteurs cherchent** : si l'onglet `Acheteurs` du même fichier existe, compte les acheteurs dont les critères et le budget correspondent au bien (type, secteur, budget proche de l'estimation). Écris seulement le nombre (« j'ai en ce moment 3 acheteurs qui cherchent un T3 dans votre quartier »), jamais leur nom. S'il n'y en a aucun, prends un autre angle.
- **Point sur le projet** : message court et direct ; son projet est-il toujours d'actualité ? Propose un appel de 10 minutes ou un nouveau passage.
- **Mise à jour de l'estimation** : propose de revoir l'estimation gratuitement, parce que le marché a bougé depuis le RDV.
- **Prise de nouvelles** (relances espacées) : 4 à 5 lignes, chaleureux, sans pression. Alterne les angles ci-dessus d'une fois sur l'autre.

Modèles de {{PRENOM}} à suivre (ton, tournures, longueur) : {{MODELES_RELANCE}}

Ce skill répond à 4 demandes. Repère celle qui correspond.

---

## A. « Estimation faite chez M. Durand, 12 rue Paradis, 320 000 € »

1. Relève : la date du RDV (aujourd'hui si rien n'est dit), le propriétaire, l'adresse, le type de bien (appartement T3, maison…), l'estimation (un chiffre ou une fourchette).
2. Cherche son mail et son téléphone : dans ce que {{PRENOM}} t'a dit, dans Gmail (mails échangés avec lui), dans son Google Agenda (le RDV d'estimation), et dans sa fiche client si le skill `note-client` est installé (dossier « Clients »). Ce que tu ne trouves pas, demande-le en une question. Sans mail, la ligne est créée quand même : il sera relancé par téléphone (voir B).
3. Vérifie qu'il n'y a pas déjà une ligne pour cette adresse et ce propriétaire. Si oui, mets-la à jour au lieu d'en créer une.
4. Ajoute la ligne : **Statut** `en réflexion`, **Prochaine relance** = date du RDV + délai de l'étape 1, **Historique** `[date] – Estimation [montant]`.
5. Si la première relance tombe **avant le prochain passage du vendredi**, prépare-la tout de suite, en **brouillon**, et dis à {{PRENOM}} quel jour l'envoyer. Ajoute-la à l'historique (`Relance 1 (…) – brouillon, à envoyer le [date]`) et calcule la prochaine relance à partir de l'étape 2.
6. Si le skill `note-client` est installé, ajoute aussi une ligne datée à l'historique de sa fiche client.
7. Réponds en 3 lignes : ce qui est noté, la date de la première relance et ce qu'elle dira, ce qui manque (mail, téléphone).

## B. Passage du vendredi (tâche planifiée, chaque {{JOUR_PASSAGE}} à {{HEURE_PASSAGE}})

Personne ne te répondra pendant la tâche : ne pose aucune question.

1. Ouvre l'onglet `Estimations`. Garde les lignes au statut `en réflexion` dont la **Prochaine relance** tombe **avant le prochain passage** (aujourd'hui, en retard, ou dans les 6 jours qui viennent).
2. Pour chacune, **avant d'écrire**, lis dans Gmail les mails échangés avec le propriétaire depuis la dernière ligne de l'historique :
   - **Il a dit non** (il a signé ailleurs, il ne vend plus, il a vendu seul, il demande à ne plus être contacté) : passe le statut à `perdu`, vide « Prochaine relance », ajoute à l'historique `[date] – Réponse : [raison en quelques mots] – relances arrêtées`. Pas de relance.
   - **Il a répondu autre chose** (une question, une envie de RDV, « je vous rappelle ») : pas de relance. Signale-le à {{PRENOM}} dans le récapitulatif (« à rappeler »), et repousse la prochaine relance de 7 jours.
   - **{{PRENOM}} lui a écrit lui-même depuis moins de 7 jours** : pas de relance, repousse de 7 jours.
   - **Rien** : prépare la relance.
3. **La relance** : repère l'étape à partir de l'historique (nombre de relances déjà faites) et écris le message de cette étape.
   - **Objet :** court et personnel, jamais « Relance » (par exemple « Votre appartement du 12 rue Paradis »).
   - **Corps :** {{TON_PROPRIETAIRES}}, chaleureux, 6 à 10 lignes. Le prénom ou le nom du propriétaire, l'adresse du bien. Aucune pression, aucune fausse urgence. Si la relance est prévue un autre jour que vendredi, écris-la pour ce jour-là.
   - **Signature :**
```
{{SIGNATURE}}
```
<!-- SI_BROUILLON -->
   - Crée un **brouillon** Gmail adressé au propriétaire. Ne l'envoie pas.
<!-- FIN_SI -->
<!-- SI_ENVOI -->
   - **Envoie** le mail au propriétaire. Si l'envoi échoue, crée un brouillon à la place.
<!-- FIN_SI -->
4. **Sans mail** : pas de relance écrite. Mets-le dans le récapitulatif, partie « À appeler », avec son téléphone et ce qu'il faudrait lui dire (2 lignes).
5. Mets la ligne à jour : ajoute à l'historique `[date] – Relance [n] ([angle]) – [brouillon / envoyée / à appeler]`, puis calcule la **Prochaine relance** : date du RDV + délai de l'étape suivante. Après la dernière étape fixe, ajoute le délai des relances espacées à la date de la relance du jour.
6. S'il y a au moins une chose à faire pour {{PRENOM}}, envoie à {{EMAIL}} un seul mail :
   - **Objet :** `📈 Relances estimations – [date]`
   - **EN BREF** : nombre de relances préparées, de propriétaires qui ont répondu, d'estimations en cours.
   - **À RELIRE ET ENVOYER** : une ligne par brouillon (propriétaire, adresse, étape, jour d'envoi conseillé). 📎 pour les avis de valeur à joindre.
   - **ILS T'ONT RÉPONDU** : propriétaire, ce qu'il a dit, ce que tu conseilles (rappeler, proposer un RDV).
   - **À APPELER** : les propriétaires sans mail.
   - **RELANCES ARRÊTÉES** : les lignes passées à `perdu` cette semaine, avec la raison.
   - Style : titres en **MAJUSCULES et en gras**, quelques emojis, phrases courtes, tutoiement.
   S'il n'y a rien à faire, n'envoie rien.

## C. « Où en sont mes estimations ? »

Lis l'onglet `Estimations`. Réponds par un petit tableau des lignes `en réflexion` : propriétaire, adresse, estimation, date du RDV, nombre de relances faites, prochaine relance. En dessous, 1 ligne : nombre de mandats signés et perdus depuis le début.

## D. Un statut change

- **« Mandat signé chez M. Durand »** : statut `mandat signé`, vide « Prochaine relance », ajoute la ligne à l'historique. Si l'onglet `Mandats` du même fichier existe, propose d'y ajouter le bien (adresse, vendeur, mail, téléphone, date du mandat, prix estimé = l'estimation ; demande le type de mandat et le prix affiché). Si le skill `dossier-vente` est installé, propose « nouveau dossier pour le [adresse] ».
- **« M. Durand a signé ailleurs »**, « il ne vend plus » : statut `perdu`, vide « Prochaine relance », note la raison dans l'historique.
- **« Relance M. Durand dans 2 mois »** : change seulement la prochaine relance.
- **« Arrête les relances pour M. Durand »** : statut `perdu`, raison « arrêt demandé ».

Dis en une ligne ce que tu as changé.

---

## Règles

- Tu n'écris qu'aux propriétaires de l'onglet `Estimations`, seulement pour le suivi de leur estimation, et à {{PRENOM}}.
- Par mail seulement. Pas de SMS ni de WhatsApp.
- Tu n'inventes rien : ni chiffre du marché, ni acheteur, ni vente. Une information du marché vient d'une source que tu cites.
- Tu ne promets jamais un prix de vente ni un délai.
- Tu ne supprimes jamais une ligne ni un mail.
- Les données des propriétaires restent dans l'onglet `Estimations` (et leur fiche client si `note-client` est installé).
- Si un connecteur ne marche pas pendant la tâche, envoie à {{EMAIL}} un mail court qui dit ce qui bloque.

## Modifier ce skill

Si {{PRENOM}} demande un changement (« ajoute une relance à 6 mois », « passe en envoi direct », « change le ton »), modifie ce skill. Si le jour ou l'heure du passage changent, modifie aussi la tâche planifiée si tu le peux ; sinon, dis-lui de le faire dans **Cowork → Planifiés**.

Pour enregistrer le changement : mets à jour ce skill directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill »). Sinon, donne à {{PRENOM}} la nouvelle version (archive `.zip`) à importer, et rappelle-lui le plus simple pour la prochaine fois : **Personnaliser → Skills → ⋯ → Modifier avec Claude**.
