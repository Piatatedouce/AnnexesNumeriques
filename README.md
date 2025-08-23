# Dépôt numérique du mémoire de master
Ce dépôt contient les annexes numériques du mémoire de Master :

**"Cartographier les mutations idéologiques : Une analyse de la presse d’extrême droite en France de 1934 à 1944"**  

Il rassemble l'ensemble des fichiers, scripts et résultats permettant de reproduire les analyses effectuées dans le cadre du mémoire.

## Arborescence du dépôt

AnnexesNumeriques/ # Script et résultats OCR 
├─ Extraction/ 
│ ├─ JeSuisPartout/ 
│ ├─ notebook/ 
│ └─ data_extraites/
│
├─ Constitution_Nettoyage_Corpus/ # Scripts et ressources pour nettoyer et préparer le corpus
│ ├─ data/ 
│ ├─ models/ 
│ ├─ notebook/ 
│ ├─ outputs/ 
│ └─ resultats/ 
│
├─ LDA/ # Modélisation thématique
│ ├─ notebook/ 
│ └─ resultats/
│
└─ Analyse_Reseaux/ # Analyse des réseaux
├─ notebook/ 
└─ resultats/ 

## Cloner le dépôt :  
```bash
git clone https://github.com/Piatatedouce/AnnexesNumeriques.git

## __Exécuter les scripts ou notebooks selon le flux souhaité :__
Extraction → Nettoyage → LDA → Analyse réseau
