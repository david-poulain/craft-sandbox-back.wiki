## Utiliser le site https://start.spring.io/ pour créer le projet.
* Project: Maven Project
* Langage: Java
* Spring boot : 2.3.4 (la dernière version stable de Spring Boot à l'heure où j'écris)
* Project Metadata : 
  * Group : com.wyn (wyn : what you need)
  * Artifact: craft-sandbox-back
  * Name: craft-sandbox-back
  * Description: A Spring Boot application to illustrate craft methods.
  * Package name: com.wyn.craftsandbox.back
* Packaging : war (le package contient toute l'application web, prête à être déployée)
* Java 11 (version de java par défaut à l'heure où j'écris)
* Aucune dépendance pour l'instant, elles seront ajoutées au besoin et à la main plus tard.

Notes : 
- J'enlève certains fichiers/dossiers autogénérés pour maven : .mvn, mvnw.cmd, mvnw
- Le projet est créé pour dépendre du parent Spring Boot (cela peut ne pas être pratique si on a besoin de mettre un pom parent corporate, réfléchir comment le supprimer)
- Set up plaform encoding to UTF8. 
- Set up compiler version to java 11. (faire des tests pour savoir s'il vaut mieux utiliser les propriétés ou la def de plugin. Je veux que mon IDE choisisse seul la bonne configuration à partir du maven.)
