# Bonnes pratiques de nommage

## Nommage des ressources FHIR

### Règle de nommage des ressources de l'entête

| Règle de nommage | Nom fichier (anglais) | Nom profil (anglais) | Id (anglais) | Titre (français) | Description (français) |
|--------------------------------|-------------|------------|-----|-------|-------------|
| **Entête** | FR+Nom ressource FHIR+Document | FR+Nom ressource FHIR+Document | fr-[nom]-document | FR [Nom] Document | Ce profil permet + [...] |
| Exemple Entête | FRBundleDocument | FRBundleDocument | fr-bundle-document | FR Bundle Document | Ce profil permet d'assembler les éléments de l'en-tête et du corps d'un document. |
| Exemple Patient | FRPatientDocument | FRPatientDocument | fr-patient-document | FR Patient Document | Ce profil représente le patient concerné par le document |

### Règle de nommage des ressources du corps

| Règle de nommage | Nom fichier (anglais) | Nom profil (anglais) | Id (anglais) | Titre (français) | Description (français) |
|--------------------------------|-------------|------------|-----|-------|-------------|
| **Corps** | FR + Nom ressource FHIR + Document | FR + Nom ressource FHIR + Document | fr-[nom]-document | Nom ressource FHIR + [Nom Profil] + Document | Nom profil + [...] |
| Exemple | FRMedicationAdministrationDocument | FRMedicationAdministrationDocument | fr-medication-administration-document | MedicationAdministration - FR Medication administartion | FRMedicationAdministrationDocument + [Description] |
| Exemple : Observation | FRObservation[contexte en anglais]Document | FRObservation[contexte en anglais]Document | fr-observation-[contexte]-document | Observation - FR Observation [contexte] | FR Observation [contexte] + [Description] |

Il faut maintenir le suffixe Document car on est à ce stade pas sur des profils génériques mais sur des profils spécifiques document.

### Règle de nommage des Extensions FHIR (En anglais)

| Règle de nommage des ressources | Nom fichier (anglais) | Nom extension (anglais) | Id (anglais) | Titre (français) | Description (français) |
|--------------------------------|-------------|---------------|-----|-------|-------------|
| **Extensions** | FR+[Nom]+Extension | FR+[Nom]+Extension | FR-[nom-en-minuscules] | FR [Nom] Extension | Extension permettant + [Description du besoin] |
| Exemple : Author Time | FRAuthorTimeExtension | FRAuthorTimeExtension | fr-author-time-extension | FR Author Time Extension | Extension permettant d'ajouter un horodatage (TS) à l'élément author d'une Composition. |

### Règle de nommage des profils de Datatypes (En anglais)

| Règle de nommage des ressources | Nom fichier (anglais) | Nom profil (anglais) | Id (anglais) | Titre (français) | Description (français) |
|--------------------------------|-------------|------------|-----|-------|-------------|
| **Datatypes** | FR+[Nom Datatype]+Document | FR+[Nom Datatype]+Document | fr-[nom-datatype]-document | FR [Nom Datatype] Document | Ce profil correspond au type de données + [Nom] + utilisé dans le document. |
| Exemple : HumanName | FRHumanNameDocument | FRHumanNameDocument | fr-human-name-document | FR Human Name Document | Ce profil correspond au type de données HumanName utilisé dans le document. |



https://interop.esante.gouv.fr/ig/documentation/bonnes_pratiques_modeler.html

Deux propositions ont émergées : l'utilisation de Fr<RessourceFHIR>Document et Fr<< RessourceFHIR >> (en se disant donc que c'est générique et pas propre au document)

- [1] Aujourd'hui, pour éviter toute ambiguïté avec FHIR FrCore, on évite d'utiliser le terme "core" dans les profils FHIR. On peut utiliser core pour les Modèles Logiques métier et cda.
- [2] Lorsqu'on aura bien avancé dans l'IG, on fera des GT FrCore pour pousser les ressources (discussions ressource par ressource) dans l'IG FrCore.

Décision : Fr<< RessourceFHIR >>
Ne pas utiliser de suffixe "Document", en se disant que les mêmes ressources sont utilisables également pour les API REST.

Dans le cas où il s'agit d'un profilage générique de la ressource de base, on prend le nommage FrMedicationAdministration (Fr<< NomRessource >>).
Dans le cas où une ressource FHIR est profilée plusieurs fois, cette règle n'est plus possible, on suffixe par le cas d'usage, exemple : FrObservationHabitusModeDeVie

A noter que les profils ne seront pas utilisables tel quel dans les APIs et nécessiteront une repasse car un certain nombre de contraintes n'ont pas de sens au niveau global (cardinalités obligatoires, MS)

* Name : FR[nomRessourceFHIR]Document (en anglais)
* Nom du fichier : FR[nom]Document similaire au Name de la ressource
* Id : fr-[nom]-document
* Title : "FHIR - [nom]" (comme le name avec des espaces et la première lettre en majuscule, préfixé par "FHIR - ")
* Description obligatoire


## Nommage des ressources métier


| Règle de nommage des ressources | Nom fichier (anglais) | Nom profil (anglais) | Id (anglais) | Titre (anglais) | Description (français) |
|--------------------------------|-------------|------------|-----|-------|-------------|
| **Entête** | FRLM+[Nom].fsh | FRLM+[Nom] | FRLM+[Nom] | FR LM + [Nom profil] | Description dans la stucturation minimal |
| Exemple Patient | FRLMPatient.fsh | FRLMPatient | FRLMPatient | Patient | Patient/Usager concerné par le document. |
| **Corps** | FR+LM+[Nom].fsh | FRLM+[Nom] | FRLM+[Nom] | FR LM + [Nom profil] | Section + [Nom] |
| Exemple | FRLMProcedure.fsh | FRLMProcedure | FRLMProcedure | FR LM Procedure | Section Acte |

* Nom du fichier : FRLM[nom] similaire au Name de la ressource (ex : FRLMImmunisation.fsh)
* Name : FRLM[nom] en anglais (ex : FRLMImmunisation) 
* Id : FRLM[nom], identique au Name, **sans tiret** (ex : FRLMImmunisation)
* Title : "FR LM [nom]" (ex : FR LM Immunisation)
* Description obligatoire en français

Nom de l'attribut en anglais, donnée technique, pour utiliser les noms européens xt-ehr afin d'approcher au mieux les modèles.
La description doit être traduite en français.

<div markdown="1" class="bg-gray">
Contrairement aux Profiles et Extensions ci-dessus (`fr-cda-[nom]`, etc.), l'`id` d'un modèle logique ne doit **pas** être en kebab-case. Pour un `Logical:`, SUSHI dérive le `StructureDefinition.type` à partir de cet `id`, et cette valeur devient directement le `path` de l'élément racine du modèle logique — alors que pour un Profile/Extension, le `type` est hérité du parent et n'est jamais affecté par l'`id`. Or l'invariant `eld-20` de `ElementDefinition` impose que `path` reste alphanumérique simple (pas de tiret). Un `id` avec des tirets (ex. `fr-lm-immunisation`) viole donc systématiquement cet invariant sur l'élément racine. D'où la nécessité d'un `id` sans tiret, identique au `name` (ex. `FRLMImmunisation`). Voir [ansforge/IG-documentation#85](https://github.com/ansforge/IG-documentation/pull/85).
</div>

Une légère déviation par rapport aux recommandations indiquées [ici](https://interop.esante.gouv.fr/ig/documentation/mod_bonnes_pratiques.html) est reconnue et validée le 1er avril 2026.

## Nommage des ressources CDA

| Règle de nommage des ressources | Nom fichier (français) | Nom profil (français) | Id (français) | Titre (français) | Description (français) |
|--------------------------------|-------------|------------|-----|-------|-------------|
| **Entête (en anglais)** | FR+CDA+[Nom] | FR+CDA+[Nom] | fr-cda-+[nom] | CDA - [nom] | L'élément de l'en-tête du CDA + Description dans la stucturation minimal |
| Exemple | FRCDAAssignedAuthor | FRCDAAssignedAuthor | fr-cda-assigned-author | CDA - assignedAuthor | L'élément de l'en-tête du CDA assignedAuthor contient les éléments permettant de décrire l'auteur. |
| Exemple: Patient | FRCDAPatient | FRCDAPatient | fr-cda-patient | CDA -patient | |
| **Corps (en français)** | | | | | Les profils FSH relatifs au corps n'ont pas encore été développés. |

* Name : FRCDA[nom] (entête en anglais, et corps en français)
* Nom du fichier : FRCDA[nom] similaire au Name de la ressource 
* Id : fr-cda-[nom] 
* Title : "CDA - [nom]" 
* Description obligatoire


Le choix du préfixe "core" est fait ici car l'ANS est responsable CDA en France.


## Choix de la langue 

- Dans FRCore, tout est en anglais (avec optionnellement une traduction française dans les descriptions
- En CDA FR, tout est en français

**Décision** écrire les titres des profils en Anglais (ex : FrObservationSocialHistory) 

# Remarques en vrac - héritage, références et autre

- L'entête se base sur les profils FrCore. 

- Le profils du corps ont un problème - ils ne permettent pas l'héritage d'Europe si on s'appuie sur les profils Fr (problèmes d'incompatibilité des références)

- Cas du Device : utiliser la ressource Device de FHIR et pas celle de l'Annuaire Santé, car celle de l'AS est spécifique équipement matériel lourd. 

- On utilisera le channel "discussions" pour indiquer nos conclusions sur des modélisations et capitaliser sur nos discussions


# Bonnes pratiques de gestion des extensions

Les extensions sont à éviter au maximum.

Si une extension est nécessaire, il faut vérifier : 
- Qu'il n'existe pas d'extension internationale qui réponde au besoin
- Qu'il n'y ait pas un attribut en R5 qui réponde au besoin (le cas échéant, regarder dans le lab report comment ils ont fait pour utiliser le mécanisme de réplication de nouveaux attributs R5 dans le fichier alias)
- Si c'est une extension de type référence : vérifier que la référence n'existe pas dans l'autre sens (par exemple Observation vers Patient plutôt que Patient vers Observation)

Il sera obligatoire de justifier la création de l'extension, idéalement dans la description de l'extension pour tracer l'étude qui a été faite pour justifier la création de l'extension.