Run below commands 

`
./mvnw org.openrewrite.maven:rewrite-maven-plugin:4.22.1:init -Ddependencies=org.openrewrite.recipe:rewrite-testing-frameworks:1.20.1 -DactiveRecipes=org.openrewrite.java.testing.junit5.JUnit5BestPractices

./mvnw rewrite:run

`

Then you can see the diff [Upgrade Junit from v4 to v5](https://github.com/heyuanliu-intel/openrewrite_demo/pull/1/commits/5e6085dda7c3769c78a8fc30eeaa611be95c09c1)