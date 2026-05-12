### lab 5 

https://github.com/user-attachments/assets/07e2cb0f-b617-4f00-8dd7-a05c22e6fc5a

# Etape 1 

Creation d'un nouveau projet Android nomme **ConvertTabs** avec le langage **Java**.

# Etape 2 

Configuration du fichier `app/build.gradle` pour utiliser AndroidX, Material Components et ViewPager2.

# Etape 3 

Creation du fichier `activity_main.xml`.

Cette interface contient :

- un `TabLayout` pour afficher les onglets ;
- un `ViewPager2` pour changer entre les fragments.

Les deux onglets affiches sont :

- **Temperature**
- **Distance**

# Etape 4 

Creation de la classe `ViewPagerAdapter.java`.

# Etape 5 

Creation du layout `fragment_temp.xml` et de la classe `TempFragment.java`.

# Etape 6 

Creation du layout `fragment_distance.xml` et de la classe `DistanceFragment.java`.

# Etape 7 

Creation du fichier `main_menu.xml` dans le dossier `res/menu`.

# Etape 8

Dans `MainActivity.java`, le bouton **Retour** d'Android est intercepte avec la methode `onBackPressed()`.
