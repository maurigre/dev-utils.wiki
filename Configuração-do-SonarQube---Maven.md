### Configuração do SonarQube - Maven

Para adicinar o Sonar ao projeto você só precisa incluir três linhas na tag ```<properties>``` do seu arquivo ```pom.xml```. Quais são estas propriedades?

```
<properties>
   <!-- O endereço que leva à sua instalação do Sonar -->
   <sonar.host.url>http://localhost:9000</sonar.host.url>
   <!-- O login do seu usuário -->
   <sonar.login>admin</sonar.login>
   <!-- a senha de acesso deste usuário -->
   <sonar.password>suasenhasupersecreta</sonar.password>
</properties>
```

Sendo assim basta executar o comando abaixo: Lembresse que o projeto tem que estar compilado. 


```
mvn compile sonar:sonar

```

Feito isto será criado um novo projeto em seu servidor Sonar, tal como na imagem a seguir. Aí é só seguir suas recomendações de melhoria e ver se algum bug foi detectado.
Configuração global

Sim, acredite: é só isto. Mas e se você não quiser ficar enviando sua senha por aí? E se tiver uma instalação do Sonar compartilhada por toda a sua equipe e quiser ter a configuração centralizada para que não precise ficar alterando seus projetos um a um? Tão fácil quanto! Basta alterar o arquivo ```settings.xml``` que estará no diretório conf da sua instalação do Maven. Vamos lá?

Na tag ```<pluginGroups>``` inclua o plugin do Sonar, tal como no exemplo a seguir:
```
<pluginGroups>
   <pluginGroup>org.sonarsource.scanner.maven</pluginGroup>
</pluginGroups>
```

E você também deverá criar um profile padrão. Isto é fácil. Basta incluir texto similar ao apresentado a seguir na tag ```<profiles>``` do seu arquivo ```settings.xml```.

```
<profiles>
  <profile>
    <id>sonar</id>
    <activation>
       <activeByDefault>true</activeByDefault>
    </activation>
    <properties>
      <!-- as mesmas que você viu no pom.xml! -->
      <!-- O endereço que leva à sua instalação do Sonar -->
      <sonar.host.url>http://localhost:9000</sonar.host.url>
      <!-- O login do seu usuário -->
      <sonar.login>admin</sonar.login>
      <!-- a senha de acesso deste usuário -->
      <sonar.password>suasenha</sonar.password>
    </properties>
  </profile>
</profiles>
```
