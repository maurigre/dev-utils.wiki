# Configurando deploy Tomcat Maven/GitLab

Como forma de preservar o usuário e senha do seu servidor TomCat e possibilitar que os devs possam realizar seu trabalho em um servidor local ou em um Docker o melhor e criar variáveis de ambiente. No nosso caso estaremos realizando esta configuração através do Linux Mint. Segue abaixo os passo a passo para criar todo este ambiente de deploy.

**1. Criando as variáveis de ambiente no sistema Linux:**

> ```bash
>  sudo xed /etc/profile 
> ```

**2. Incluir no final do arquivo estas informações:**

Vamos criar a variável TOMCAT_DEPLOY_HOMOLOG_HOST esta será responsável em informar para o maven o servidor Tomcat onde sera feito o deploy. Esta variável pode ser um numero IP (127.0.0.1) ou DNS (tomcat.seudominio.com.br). No nosso exemplo iremos adotar o IP. 
> ```bash
>  export TOMCAT_DEPLOY_HOMOLOG_HOST='127.0.0.1' 
> ```

Criaremos agora as variáveis de ambiente com a informação do nome de usuário (TOMCAT_DEPLOY_HOMOLOG_USER) e senha (TOMCAT_DEPLOY_HOMOLOG_PASSWORD) do nosso Tomcat.
> ```bash
> export TOMCAT_DEPLOY_HOMOLOG_USER='tomcat'
> export TOMCAT_DEPLOY_HOMOLOG_PASSWORD='tomcat'
> ```

>_Obs.: Estes nomes de variáveis podem ser da sua escolha, você que decide, mais depois de decidir estes nomes se tornaram padrão em todo o esquema de deploy da sua aplicação no Tomcat._

### Preparando o seu projeto para deploy no ambiente local.

Iremos acessar a pasta `.m2` do nosso Maven local. Esta pasta esta localizada na nossa pasta de usuário. 
Exemplo: `cd /home/seu-usuario/.m2`

**O que e a pasta .m2?**<br>
**R:** A pasta .m2 e pasta do Maven que utiliza este diretório local armazenamento de configurações/repositório dos artefatos/dependências baixadas da internet. 

Nesta pasta temos que criar o arquivo `settings.xml`, caso o mesmo não exista. O conteúdo deste arquivo no nosso tutorial deve ser incluído os dados abaixo:

> ```bash
> <settings>
>     <servers>
>         <server>
>             <id>tomcat-deploy</id>
>             <username>${env.TOMCAT_DEPLOY_HOMOLOG_USER}</username>
>             <password>${env.TOMCAT_DEPLOY_HOMOLOG_PASSWORD}</password>
>         </server>
>     </servers>
> </settings>
> ```


### Preparando o seu projeto para deploy no ambiente remoto.

**1. Criar no seu projeto a pasta `.m2` contendo o arquivo `settings.xml` com o conteúdo:**

> ```bash
> <settings>
>     <servers>
>         <server>
>             <id>tomcat-deploy</id>
>             <username>${env.TOMCAT_DEPLOY_HOMOLOG_USER}</username>
>             <password>${env.TOMCAT_DEPLOY_HOMOLOG_PASSWORD}</password>
>         </server>
>     </servers>
> </settings>
> ```

**2. Adicione o plugin `tomcat-maven-plugin` no build do `pom.xml`:**
> ```bash
> <plugin>
>       <groupId>org.codehaus.mojo</groupId>
>       <artifactId>tomcat-maven-plugin</artifactId>
>       <configuration>
>             <server>tomcat-deploy</server>
>             <url>http://${env.TOMCAT_DEPLOY_HOMOLOG_HOST}:8443/manager/text</url>
>             <path>/${build.finalName}</path>
>             <update>true</update>
>       </configuration>
> </plugin>
> ```
**3. Crie o arquivo na raiz do seu projeto o arquivo `.gitlab-ci.yml`.**<br>
Exemplo básico do conteúdo: 

> ```bash
> image:  maven:3.6.3-jdk-8
>
> stages:
>   - build
>   - test
>   - deploy
>
> variables:
>   MAVEN_CLI_OPTS: "-s .m2/settings.xml --batch-mode"
>
> cache:
>   key: mavenrepo
>   paths:
>     - ./.m2/repository/
>     - target/
>
> build:
>   stage: build
>   script:
>     - mvn $MAVEN_CLI_OPTS compile
>
> test:
>   stage: test
>   script:
>     - mvn $MAVEN_CLI_OPTS test
>
> deploy:
>   stage: deploy
>   script:
>     - mvn $MAVEN_CLI_OPTS tomcat:deploy
>   only:
>     - branches
> ```

Acesse o GitLab do seu projeto e em **Settings->CI/CD->Environment** variables e inclua as variáveis `TOMCAT_DEPLOY_HOMOLOG_HOST`, `TOMCAT_DEPLOY_HOMOLOG_USER` e `TOMCAT_DEPLOY_HOMOLOG_PASSWORD`.




