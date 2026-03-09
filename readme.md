# TP : Injection de dépendances avec Réflexion en Java

## Objectif

Ce projet a pour objectif de comprendre les principes de **l'injection de dépendances** et de la **programmation dynamique en Java** en utilisant la **réflexion (Reflection)**.

L'application lit les noms des classes depuis un fichier de configuration et crée les objets dynamiquement au moment de l'exécution.

---

# Structure du Projet
![Structure du projet](screens/img0.jpg)

---

# Description des Composants

## 1. Couche DAO

### Interface `IDao`

Définit une méthode permettant de retourner une valeur numérique.




### Implémentation `DaoImpl`



### Implémentation `DaoImpl2`



---

## 2. Couche Métier

### Interface `IMetier`




### Implémentation `MetierImpl`

Multiplie la valeur retournée par DAO par **2**.

   


### Implémentation `MetierImpl2`

Divise la valeur retournée par DAO par **2**.




---

# Couche Présentation

La classe `Presentation2` utilise **la réflexion** pour :

1. Lire les noms des classes depuis `config.txt`
2. Créer les objets dynamiquement
3. Injecter la dépendance `DAO` dans `Metier`
4. Exécuter la méthode `calcul()`




---

# Fichier de Configuration

Créer un fichier **config.txt** dans la racine du projet :



---

# Exemple d'Exécution

Si `config.txt` contient :

```
dao.DaoImpl
metier.MetierImpl
```

# <u> Sortie </u>:

![Sort1](screens/img2.jpg)


---

# Autre Exemple

Si on utilise les nouvelles classes :

```
dao.DaoImpl2
metier.MetierImpl2
```

Calcul :

```
30 / 2 = 15
```

# <u> Sortie </u>:


![alt text](screens/img1.jpg)


---


# Avantages de cette approche

* Code **flexible**
* **Faible couplage** entre les classes
* Possibilité de **changer l'implémentation sans modifier le code**
* Meilleure **maintenabilité**

---
