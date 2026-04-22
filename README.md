# Documentation du Projet : Mesure de Performance (Asservissement)

## Description
Ce programme LabVIEW NXG est conçu pour mesurer précisément le temps d'exécution d'une opération de calcul répétitive. Il sert de banc d'essai (benchmarking) pour comparer l'efficacité de différentes structures de programmation, notamment l'utilisation des boucles avec registres à décalage.

## Architecture du Code
Le programme utilise une **Structure de Séquence Plate (Flat Sequence)** divisée en trois étapes chronologiques obligatoires :

1.  **Étape 1 (Initialisation) :** Capture du temps système initial à l'aide de la fonction `Tick Count (ms)`.
2.  **Étape 2 (Cœur du calcul) :** * Exécution d'une **Boucle For** basée sur le nombre d'itérations défini par l'utilisateur.
    * Utilisation d'une **Structure de Condition (Case Structure)** permettant de tester différentes méthodes de calcul (ici : *"for loop with shift reg"*).
    * Emploi d'un **Registre à Décalage (Shift Register)** pour incrémenter une valeur à chaque passage, simulant une charge de travail processeur.
3.  **Étape 3 (Résultat) :**
    * Capture du temps système final.
    * Soustraction (Temps Final - Temps Initial) pour déterminer la durée totale d'exécution.
    * Affichage du résultat dans l'indicateur de performance.

## Interface Utilisateur (Contrôles et Indicateurs)
| Élément | Type | Description |
| :--- | :--- | :--- |
| **#of loops** | Entrée (I32) | Nombre total d'itérations à effectuer (ex: 2 147 483 647). |
| **method** | Entrée (Enum) | Permet de choisir entre différentes méthodes de test. |
| **for shift** | Sortie (I32) | Affiche la valeur finale accumulée (vérification du calcul). |
| **time [ms]** | Sortie (U32) | Temps total écoulé pour l'opération en millisecondes. |

## Configuration Requise
* **Logiciel :** LabVIEW NXG 5.0.0 ou version ultérieure.
* **Matériel :** Compatible avec tout processeur supportant l'environnement LabVIEW.

## Mode d'Emploi
1. Définissez le nombre d'itérations dans le champ `#of loops`.
2. Sélectionnez la méthode `"for loop with shift reg"`.
3. Lancez l'exécution du VI.
4. Le résultat s'affichera dans `time [ms]` une fois la séquence terminée.

## Notes Techniques
* L'utilisation de la **Séquence Plate** est indispensable ici pour forcer LabVIEW à terminer la capture du temps de début avant de lancer la boucle, et à attendre la fin de la boucle avant de capturer le temps final.
* Ce type de test est couramment utilisé pour l'optimisation d'algorithmes de surveillance et d'asservissement en temps réel.# Asservissement_Numerique_ZAFIMAMY_Floreste_Projet25
