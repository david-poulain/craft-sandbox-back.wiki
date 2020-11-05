Les tests d'intégration sont essentiels pour tester que la configuration de vos différentes beans et leur intégration dans le framework spring est correcte.

On peut utiliser deux approches : TestRestTemplate (avec serveur) vs MockMVC (sans serveur). see https://spring.io/guides/gs/testing-web/
On utilise MockMVC dans le projet.

https://dzone.com/articles/learn-how-to-use-junit-5-to-test-your-spring-boot
https://developer.okta.com/blog/2019/03/28/test-java-spring-boot-junit5


Afin de séparer les tests d'integration des test unitaires il faut utiliser le plugin maven failsafe.

Les tests d'intégrations utilisant des bases embeded (ex:h2) devraient être indépendant, il faut utiliser
@DirtiesContext avec les différents classMode

https://www.baeldung.com/spring-dirtiescontext