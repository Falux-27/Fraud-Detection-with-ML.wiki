# Détection de Fraude et de blanchiment dans les Graphes de Transactions 

Bienvenue sur la documentation du projet **Fraude/AML**.  
Ce projet vise à résoudre les défis posés par la détection des schémas de fraude et de blanchiment d'argent   
complexes dans les réseaux de transactions bancaires
# Contenu
* **[Contexte Général et Problématique](#1-contexte-général-et-problématique)**
* **[Limites des Modèles Existant](#2-Limites-des-Modèles-Existant)**
* **[Objectif: L'Architecture GAGA
](#3-Objectif--larchitecture-gaga)**
* **[[Intro GAGA | GAGA summary ]]**
* **[[Fonctionnment de GAGA | Processus GAGA ]]**
* **[[Features Engineering | Pré‐traitement des données]]**
 
## 1. Contexte Général et Problématique🚩
La détection d'activités illicites (fraude et blanchiment d'argent) est rendue difficile par la nature   
même des schémas illégaux.  
Les fraudeurs s'appuient sur des techniques de dissimulation qui créent des motifs complexes dans   
le graphe de transactions.Ces motifs incluent par exemple :

* **Layering (Empilement) :** Fractionnement des fonds et transferts successifs pour masquer l'origine.

* **FAN-OUT / FAN-IN :** Schémas de dispersion (une source vers plusieurs destinataires)   
et de regroupement (plusieurs sources vers un destinataire).

* **Motifs Multi-hop :** La fraude se propage sur plusieurs niveaux de connexion (k-hops),   
rendant l'identification impossible sans analyser la structure globale.

Ces comportements sont **hétérophiles** (les nœuds suspects ne ressemblent pas à leurs   
voisins immédiats) et ne sont pas détectables par une simple analyse de compte.

## 2. Limites des Modèles Existant 
Les approches classiques échouent à capturer l'intelligence structurelle derrière ces schémas.

  * **Modèles Basés sur les Règles et ML Local:** ces modèles se concentrent uniquement sur :

  > Des anomalies locales (ex : une transaction unique très élevée).

  >  Des caractéristiques individuelles des nœuds (ex : solde, ancienneté du compte).

   Ils sont intrinsèquement incapables de :

  >  Gérer la complexité multi-hop : ils manquent les liens faibles et les intermédiaires cruciaux. 

  >  Détecter la fraude dissimulée : Un motif complet peut impliquer de nombreux petits   
transferts non suspects individuellement, mais très suspects collectivement.

* **Illustration du Manque:**
Si le blanchiment s'effectue via une chaîne ***A → B → C → D***, où **A** et **D** sont éloignés (3 hops),   
et que seule la combinaison de toutes ces transactions révèle l'intention, les modèles classiques,   
centrés sur un seul nœud, ne verront qu'un bruit transactionnel normal.

## 3. Objectif: L'Architecture GAGA( Group AGgregation enhanced TrAnsformer)

L'objectif principal est de développer et d'implémenter une architecture basée sur les graphes capable de  
capturer et d'analyser l'intégralité du motif de fraude pour une détection plus précise.