# 1/ Création de l'IG Document core 

L'IG document core a pour but de reprendre tout l'existant de l'information métier fait jusqu'alors en CDA et de l'adapter à FHIR pour anticiper l'espace européen des données de santé. L'IG document core aura trois composantes détaillées ci-dessous.

## Les modèles logiques métiers

Les modèles logiques métiers permettant de décrire les informations identifiées comme étant nécessaire par les professionnels du soin dans les différentes catégories - ce modèle logique est agnostique de tout standard et permet de faire le pivot entre CDA et FHIR.

Héritage : aucun, héritage MOS à voir dans une seconde itération

## Les modèles logiques CDA

Les modèles logiques CDA permettant de décrire précisément la structure CDA en utilisant les outils HL7 : IG Publisher, modèle logique CDA standard. L'ajout d'[exemples](https://github.com/ansforge/interop-outil-cda-testcontenucda3.0-outil-validation-documents-cda/tree/main/ExemplesCDA) dans l'IG permettra de valider la conformité des exemples vis à vis des modèles logiques créés.

Héritage : https://hl7.org/cda/stds/core/

## Les profils FHIR 

Les profils FHIR pour l'entête et le corps du document

Héritage : 
- FrCore pour tous les profils possibles

# 2 / Création de l'IG par document (ex. CR-BIO)

Pré-requis - IG Document Core

L'objectif est ici de créer un IG par document (par exemple l'IG CR-Bio).
Chacun de ces IGs devra avoir un squelette similaire, avec les ressources profilées spécifiquement pour chaque document.
Chacun de ces IG document (ex. CR-Bio) héritera de l'IG Document Core et des spécifications européennes (lab report européen).
A prévoir : potentielles incohérences entre lab report Europe et IG Document Core, à étudier au cas par cas.

Héritage : les guides spécifiques HL7 Europe (en utilisant imposeProfile s'il y a double héritage)

Problèmes identifiés : 
- comment réutiliser des BackboneElement "section" issus du document core dans les IGs documentaires ?

