# Bonnes pratiques de nommage

https://interop.esante.gouv.fr/ig/documentation/bonnes_pratiques_modeler.html

Deux propositions ont émergées : l'utilisation de Fr<RessourceFHIR>Document et Fr<< RessourceFHIR >> (en se disant donc que c'est générique et pas propre au document)

- [1] Aujourd'hui, pour éviter toute ambiguïté avec FHIR FrCore, on évite d'utiliser le terme "core" dans les profils FHIR. On peut utiliser core pour les Modèles Logiques métier et cda.
- [2] Lorsqu'on aura bien avancé dans l'IG, on fera des GT FrCore pour pousser les ressources (discussions ressource par ressource) dans l'IG FrCore.

Décision : Fr<< RessourceFHIR >>
On utilise pas le suffixe "Document", en se disant que les mêmes ressources sont utilisables également pour les API REST.

Dans le cas où il s'agit d'un profilage générique de la ressource de base, on prend le nommage FrMedicationAdministration (Fr<< NomRessource >>).
Dans le cas où une ressource FHIR est profilée plusieurs fois, cette règle n'est plus possible, on suffixe par le cas d'usage, exemple : FrObservationHabitusModeDeVie


## Choix de la langue 


- Dans FrCore, tout est en anglais
- En CDA FR, tout est en français

**Décision** écrire les titres des profils en Anglais (ex : FrObservationSocialHistory) 

- [ ] TODO Nicolas : informer les travaux CDA --> FHIR et informer qu'on est en train de travailler sur les profils

# Héritage des profils

- L'entête se base sur les profils FrCore

- Le profils du corps ont un problème - ils ne permettent pas l'héritage d'Europe si on s'appuie sur les profils Fr (problèmes d'incompatibilité des références)

- Cas du Device : utiliser la ressource Device de FHIR et pas celle de l'Annuaire Santé, car celle de l'AS est spécifique équipement matériel lourd. 


- On utilisera le channel "discussions" pour indiquer nos conclusions sur des modélisations et capitaliser sur nos discussions