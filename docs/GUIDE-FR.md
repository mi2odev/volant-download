# Volant — guide d'utilisation

Volant gère une auto-école sur un seul ordinateur, sans Internet : élèves et dossiers, planning des leçons,
examens, paiements et reçus, moniteurs, véhicules, dépenses et rapports. L'application est en français, en arabe
et en anglais (Paramètres › Apparence) : le changement est immédiat.

Conventions : montants en dinars entiers (DZD), dates `jj/mm/aaaa`, semaine du samedi au vendredi, téléphones au
format `+213…` (vous pouvez taper `0550 12 34 56`, Volant le convertit).

## 1. Premier démarrage

1. L'assistant demande le nom de l'auto-école (français et arabe), l'adresse, le téléphone, le logo, puis crée le
   compte **Gérant** (mot de passe d'au moins 8 caractères).
2. Les règles de formation ont des valeurs par défaut (âge minimum par catégorie, heures avant créneau et circulation,
   délai avant de repasser, pourcentage payé exigé avant chaque épreuve). Vérifiez-les dans **Paramètres › Formation**.
3. Les tarifs par catégorie (prix, heures incluses, prix de l'heure supplémentaire) se règlent dans
   **Paramètres › Formation**.

L'essai complet dure 14 jours. Ensuite, sans licence, Volant passe en **lecture seule** : tout reste consultable,
imprimable et exportable, et les sauvegardes continuent ; seules les modifications sont bloquées.

## 2. Raccourcis

| Touche | Action |
| --- | --- |
| `Ctrl+K` | Recherche globale : élève, téléphone, n° de reçu, plaque, page… |
| `Ctrl+N` | Nouveau (élève, leçon, paiement, dépense… selon la page) |
| `F5` | Actualiser la page |
| `Échap` | Fermer la fenêtre ou revenir en arrière |
| `F1` | Aide de la page |

## 3. Rôles

| Rôle | Peut |
| --- | --- |
| Gérant | tout, y compris les paramètres, les utilisateurs, les rapports et le journal d'activité |
| Secrétaire | élèves, dossiers, planning, inscriptions et résultats d'examens, encaissements, relances ; pas d'annulation de reçu, de dépenses, de rapports ni de paramètres |
| Moniteur | voir son planning, marquer ses leçons (faite / absent) et relever les kilomètres |

Chaque action sensible (paiement, annulation, résultat d'examen, suppression…) est inscrite dans le
**journal d'activité** (Paramètres › Journal).

## 4. Élèves

- **Nouvel élève** : nom et prénom (français et arabe), date de naissance, téléphone de l'élève et d'un parent,
  photo (webcam ou fichier). Puis l'inscription : catégorie, prix, remise, heures incluses.
- **Dossier** : cochez chaque pièce reçue (acte de naissance, certificat médical avec sa date d'expiration, photos,
  groupe sanguin, résidence, copie de la pièce d'identité, timbre fiscal, et vos pièces ajoutées dans les paramètres).
  Volant refuse l'inscription à un examen tant que le dossier n'est pas complet (réglable).
- **Fiche élève** : solde, heures faites et restantes, leçons, paiements, examens, documents scannés, messages envoyés.
- **Importer** une liste Excel existante : Élèves › Importer ; un rapport indique les lignes refusées et pourquoi.
- **Clôturer** une formation : permis obtenu ou abandon (avec motif). L'historique est conservé.

## 5. Planning

- Vue semaine par moniteur ou par véhicule. Cliquez sur un créneau libre pour planifier une leçon.
- Volant refuse les conflits : même élève, même moniteur ou même véhicule à la même heure, moniteur non habilité pour
  la catégorie, véhicule hors service ou papiers expirés.
- **Plusieurs leçons d'un coup** : dans « Nouvelle leçon », choisissez **Répéter** et le nombre de leçons. Les jours de
  repos sont sautés ; les dates impossibles sont listées avec la raison.
- **Rappels** : l'onglet « Rappels » liste les élèves du prochain jour de leçons. « Rappeler le suivant » ouvre WhatsApp
  avec le message prêt ; il ne reste qu'à l'envoyer.
- Dans la fiche élève, **Envoyer le planning** transmet ses prochaines leçons par WhatsApp.
- Pour déplacer une séance planifiée, **glissez-la** vers une autre heure ou un autre jour (par quarts d'heure).
  « Annuler » dans le message la remet à sa place.
- Marquez chaque leçon **faite** (avec les kilomètres de début et de fin) ou **absent**. Les leçons non marquées
  apparaissent dans « À traiter » sur le tableau de bord.
- **Cours de code** collectifs : feuille de présence.
- **Paie des moniteurs** : Moniteurs › Paie du mois (heures pratiques × taux, heures de code, absences), imprimable.

## 6. Examens

1. Créez la **session** donnée par la direction : date, heure, épreuve (Code, Créneau, Circulation), catégorie,
   nombre de places, lieu, frais par candidat.
2. **Remplir les places** : Volant liste tous les élèves avec, pour chacun, la raison s'il n'est pas prêt
   (âge, dossier, heures, épreuve précédente, délai de 15 jours après un échec, paiement insuffisant). Les élèves prêts
   sont proposés en premier.
3. Imprimez les **convocations** (une page A5 par candidat) ou envoyez-les par WhatsApp / SMS.
4. Le jour de l'examen, saisissez les **résultats** : admis, ajourné, absent. Après la réussite de la circulation,
   la formation peut être clôturée « permis obtenu » et un message de félicitations est proposé.

## 7. Paiements et relances

- **Encaisser** : montant, mode (espèces, chèque, virement, CCP, BaridiMob) et référence (obligatoire pour chèque,
  virement et CCP). Le reçu est numéroté `AAAA-000001`, imprimé en A5 (ou A4) avec le montant en
  lettres en français et en arabe. Une réimpression porte la mention **DUPLICATA**.
- **Annuler** un reçu : uniquement avec un motif. Le reçu n'est jamais supprimé ; il reste barré dans les listes.
- **Journal de caisse** du jour : tous les reçus, les dépenses, les totaux par mode et la caisse nette, imprimable.
- **Relances** : la liste des élèves en retard de paiement, avec envoi d'un message par WhatsApp, SMS ou copie.
  Les modèles de messages se modifient dans Paramètres › Messages (champs `{nom}`, `{reste}`, `{date}`, `{ecole}`…).

## 8. Véhicules et dépenses

- Chaque véhicule a ses **papiers** (assurance, contrôle technique, vignette, attestation double commande) avec leur
  date d'expiration. Le tableau de bord prévient 30 jours avant l'expiration et quand la vidange approche (500 km).
- Renouveler un papier enregistre son coût comme dépense. La **vidange** remet le compteur d'entretien à zéro.
- **Dépenses** : carburant (litres, kilométrage), entretien, loyer, salaires… par catégorie et par véhicule.
  Une dépense ne se supprime pas : elle s'annule avec un motif.

## 9. Rapports

Rapports › choisissez la période (ce mois, mois dernier, cette année, année dernière ou dates libres) :

- **Finances** : encaissé, dépenses, résultat, reste à encaisser, répartition par mode et par catégorie, courbe.
- **Élèves** : nouvelles inscriptions, permis obtenus, abandons, élèves en formation, par catégorie.
- **Examens** : présentés, admis, ajournés, absents, taux de réussite et réussite à la première tentative.
- **Moniteurs** : leçons, heures, absences, taux de réussite de leurs élèves.
- **Véhicules** : leçons, heures, kilomètres, coût et coût au kilomètre.

**Imprimer** produit le rapport complet avec graphiques (ou un PDF) ; **Exporter Excel** crée un classeur avec
une feuille par partie. Chaque liste de l'application s'imprime et s'exporte de la même façon.

## 10. Sauvegardes et sécurité

- La base de données est **chiffrée**. Une sauvegarde automatique est faite chaque jour (14 conservées) dans le
  dossier de données, et éventuellement dans un second dossier (clé USB, disque externe).
- **Définissez un mot de passe de sauvegarde** (Paramètres › Sauvegardes) : sans lui, une sauvegarde ne peut être
  restaurée que sur le même ordinateur et le même compte Windows.
- **Restaurer** : Paramètres › Sauvegardes › Restaurer depuis un fichier (`.volantbackup`).
- Le tableau de bord rappelle quand la dernière sauvegarde est trop ancienne.

## 11. Changer d'ordinateur

1. Ancien PC : définissez un mot de passe de sauvegarde, puis **Sauvegarder maintenant**.
2. Nouveau PC : installez Volant, faites l'assistant, puis **Restaurer depuis un fichier**.
3. Envoyez le nouvel identifiant machine (Paramètres › Licence) à votre revendeur pour recevoir une nouvelle clé.

## 12. Licence

Paramètres › Licence affiche l'identifiant de l'ordinateur. Le bouton **Envoyer au revendeur (WhatsApp)** prépare le
message. Collez la clé reçue et cliquez sur **Activer** : l'activation fonctionne sans Internet.
