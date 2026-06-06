# Analyse du challenge Android Snake

## Informations générales

* **Réalisé par :** Ibtissam EL BEKKALI
* **Application analysée :** Snake
* **Package Android :** `com.pwnsec.snake`
* **Classe principale :** `com.pwnsec.snake.MainActivity`
* **Classe cible :** `com.pwnsec.snake.BigBoss`
* **Outil d’analyse statique :** JADX-GUI
* **Environnement d’exécution :** Android Emulator
* **Méthode de validation :** interface Android et Logcat
* **Cadre :** challenge pédagogique autorisé

> Ce laboratoire a été réalisé exclusivement dans un environnement pédagogique et contrôlé. Les techniques étudiées ne doivent pas être utilisées sur une application ou un appareil sans autorisation explicite.

---

## 1. Objectif

L’objectif de ce laboratoire était d’analyser le fonctionnement interne de l’application Android **Snake**, d’identifier les protections mises en place et de comprendre le mécanisme permettant de déclencher la génération du flag.

Le travail documenté comprend :

1. l’analyse de `MainActivity` avec JADX ;
2. l’identification des contrôles de root ;
3. l’analyse de la classe `BigBoss` ;
4. l’identification de la méthode native `stringFromJNI()` ;
5. l’exécution du flux attendu dans l’émulateur ;
6. la récupération du flag dans les journaux Android.

---

## 2. Périmètre et règles éthiques

La seule cible du laboratoire était l’APK pédagogique du challenge Snake.

Les règles suivantes ont été respectées :

* aucune application de production n’a été analysée ;
* aucune cible externe n’a été testée ;
* aucune donnée personnelle n’a été utilisée ;
* aucune infrastructure distante n’a été attaquée ;
* les manipulations ont été limitées à un émulateur Android ;
* les résultats ont été documentés uniquement dans le cadre du challenge.

---

## 3. Analyse de `MainActivity`

L’APK a été ouverte dans JADX-GUI.

Dans l’arborescence du projet, le package suivant a été identifié :

```text
com.pwnsec.snake
```

La classe principale de l’application était :

```text
MainActivity
```

![Analyse de MainActivity dans JADX](screenshots/01_jadx_mainactivity_protections.png)

### Éléments observés

La capture montre notamment le chargement de la bibliothèque native :

```java
System.loadLibrary("snake");
```

Elle montre également plusieurs méthodes liées à la détection de l’environnement :

```text
checkForDangerousBinaries
checkForRootManagementApps
checkForRootShell
checkForWritablePaths
isDeviceRooted
```

Dans la méthode `checkForDangerousBinaries()`, plusieurs chemins associés au root sont vérifiés, notamment :

```text
/sbin/su
/system/bin/su
/system/xbin/su
```

Le code utilise une logique proche de :

```java
new File(path).exists()
```

Lorsqu’un fichier suspect est trouvé, la méthode peut retourner une valeur indiquant que l’appareil est rooté.

### Interprétation

Ces contrôles expliquent pourquoi l’application peut se fermer ou refuser de fonctionner dans un environnement rooté ou modifié.

La bibliothèque native `snake` indique également qu’une partie importante de la logique du challenge est implémentée en code natif.

---

## 4. Analyse de la classe `BigBoss`

La classe suivante a ensuite été analysée :

```text
com.pwnsec.snake.BigBoss
```

![Analyse de la classe BigBoss](screenshots/02_jadx_classe_bigboss.png)

### Chargement de la bibliothèque native

La classe charge elle aussi la bibliothèque :

```java
System.loadLibrary("snake");
```

### Constructeur

La classe possède un constructeur recevant une chaîne de caractères :

```java
public BigBoss(String str)
```

Le constructeur appelle la méthode native :

```java
stringFromJNI(str)
```

Il vérifie ensuite si la chaîne reçue correspond à :

```text
Snaaaaaaaaaaaaaake
```

Lorsque cette condition est satisfaite, le résultat renvoyé par la fonction native est converti en texte avec :

```java
hexToAscii(...)
```

puis écrit dans les logs Android avec :

```java
Log.d("BigBoss", ...)
```

### Méthode native

La méthode suivante est déclarée :

```java
public native String stringFromJNI(String str);
```

La génération du flag n’est donc pas directement visible dans le code Java. Elle est réalisée dans la bibliothèque native chargée par l’application.

---

## 5. Flux technique identifié

L’analyse permet de comprendre le flux général suivant :

```text
Démarrage de MainActivity
        ↓
Vérifications root / émulateur / environnement
        ↓
Lecture des données préparées pour le challenge
        ↓
Création d’un objet com.pwnsec.snake.BigBoss
        ↓
Transmission de la chaîne attendue
        ↓
Appel de stringFromJNI()
        ↓
Conversion hexadécimale vers ASCII
        ↓
Écriture du flag dans Logcat
```

La classe `BigBoss` constitue donc le point central de la génération du flag.

---

## 6. Validation dans l’émulateur

Après la préparation de l’application et le déclenchement du flux prévu par le challenge, l’application a affiché un écran dédié à Big Boss.

![Résultat visible dans l’application Snake](screenshots/03_application_snake_resultat.png)

Le texte visible était :

```text
Here's to you Boss
1932 1996
```

### Interprétation

Cette interface confirme que l’application a atteint un état différent de son comportement de blocage initial.

Elle constitue une validation visuelle du déclenchement du scénario du challenge.

Cependant, le flag complet n’est pas affiché directement dans l’interface graphique. Il est écrit dans les journaux Android.

---

## 7. Récupération du flag dans Logcat

Les journaux Android ont été consultés afin de rechercher les messages associés au package :

```text
com.pwnsec.snake
```

![Flag du challenge dans Logcat](screenshots/04_logcat_flag.png)

La capture montre plusieurs événements liés à l’exécution de `MainActivity`.

La ligne principale est associée au tag :

```text
BigBoss
```

Le flag observé est :

```text
PWNSEC{W3'r3_N0t_T00l5_0f_The_g0v3rnm3n7_0R_4ny0n3_3ls3}
```

Une autre ligne visible indique :

```text
Skull Face data: com.pwnsec.snake.BigBoss@14a52b7
```

### Interprétation

La présence d’une instance de :

```text
com.pwnsec.snake.BigBoss
```

dans les logs confirme que la classe cible a bien été instanciée.

La ligne portant le tag `BigBoss` confirme que :

1. le constructeur a été appelé ;
2. la chaîne attendue a été acceptée ;
3. la fonction native `stringFromJNI()` a été exécutée ;
4. le résultat a été transformé en texte ;
5. le flag a été publié dans Logcat.

---

## Conclusion

Ce laboratoire m’a permis d’analyser une application Android combinant du code Java et une bibliothèque native.

L’analyse de `MainActivity` a révélé plusieurs mécanismes de détection de root ainsi que le chargement de la bibliothèque `snake`.

L’analyse de la classe `BigBoss` a montré que le constructeur vérifie une chaîne précise, appelle la méthode native `stringFromJNI()` et écrit le résultat dans Logcat.

L’exécution du challenge a affiché l’écran Big Boss dans l’émulateur, puis le flag suivant a été récupéré dans les journaux Android :

```text
PWNSEC{W3'r3_N0t_T00l5_0f_The_g0v3rnm3n7_0R_4ny0n3_3ls3}
```

Le challenge a donc été validé avec succès dans l’environnement pédagogique utilisé.

**Laboratoire réalisé par Ibtissam EL BEKKALI.**
