### Tutorial SonarQube - Instalação Docker

Editar o arquivo de configuração do sistema.

```
vi /etc/sysctl.conf
```

Insira as seguintes linhas no final deste arquivo.

```
vm.max_map_count=262144

fs.file-max=65536
```

Habilite a configuração do sistema.

```
sysctl -p
```
Crie um arquivo de configuração chamado 99-sonarqube.conf.

```
vi /etc/security/limits.d/99-sonarqube.conf
```
Aqui está o conteúdo do arquivo.

```
root   -   nofile   65536
root   -   nproc    7610
```

Reinicie o computador.
```
reboot
```
Instale o serviço Docker.

```
apt-get update
apt-get install docker.io
```

Baixe a imagem do SonarQube Docker no repositório online.

```
 docker pull sonarqube
```

Liste as imagens Docker instaladas em seu sistema.

```
docker images
```

Aqui está a saída de comando:
```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
sonarqube           latest              3287e6831017        3 weeks ago         461MB

```
Crie volumes docker para armazenar os dados persistentes do SonarQube.
```
docker volume create sonarqube-conf 

docker volume create sonarqube-data

docker volume create sonarqube-logs

docker volume create sonarqube-extensions

```

Verifique os diretórios de dados persistentes.

```
docker volume inspect sonarqube-conf 

docker volume inspect sonarqube-data

docker volume inspect sonarqube-logs

docker volume inspect sonarqube-extensions
```

Opcionalmente, crie links simbólicos para um local de acesso mais fácil.

```
mkdir /sonarqube

ln -s /var/lib/docker/volumes/sonarqube-conf/_data /sonarqube/conf

ln -s /var/lib/docker/volumes/sonarqube-data/_data /sonarqube/data

ln -s /var/lib/docker/volumes/sonarqube-logs/_data /sonarqube/logs

ln -s /var/lib/docker/volumes/sonarqube-extensions/_data /sonarqube/extensions
```

Inicie um contêiner SonarQube com armazenamento de dados persistente.

```
docker run -d --name sonarqube -p 9000:9000 -p 9092:9092 -v sonarqube-conf:/opt/sonarqube/conf -v sonarqube-data:/opt/sonarqube/data -v sonarqube-logs:/opt/sonarqube/logs -v sonarqube-extensions:/opt/sonarqube/extensions sonarqube
```

Aqui está a saída de comando:
```

348b4ab00defe8e3621a61e5899d4eb04dd533046fce4cf2c5b0163f0717bd50
```

Em nosso exemplo, a imagem sonarqube foi usada para iniciar um novo contêiner.

O novo contêiner tem armazenamento de dados persistente.

O ID do contêiner é 348b4ab00defe8e3621a61e5899d4eb04dd533046fce4cf2c5b0163f0717bd50.

Abra seu navegador e insira o endereço IP do seu servidor web mais :9000

Em nosso exemplo, a seguinte URL foi inserida no Navegador:

```
• http://192.168.15.10:9000
```

O Dashboard do SonarQube será apresentado.

Clique no botão Login e use o nome de usuário e senha padrão sonarqube.

• Nome de usuário padrão: ```admin```

• Senha padrão: ```admin```


Verifique o status dos contêineres usando o seguinte comando:

```
docker ps -a
```

Verifique o estado de um contêiner.
```
docker ps -a -f name=sonarqube
```

Para parar um contêiner, use o seguinte comando:
```
docker container stop sonarqube
```

Para iniciar um contêiner, use o seguinte comando:
```
docker container start sonarqube
```

Para reiniciar um contêiner, use o seguinte comando:
```
docker container restart sonarqube
```

Em caso de erro, use o seguinte comando para verificar os registros do contêiner.
```
docker logs sonarqube
```

Em nossos exemplos, demonstramos como gerenciar contêineres SonarQube.

Related Posts

[`Fontes - techexpert`](https://techexpert.tips/pt-br/sonarqube-pt-br/sonarqube-instalacao-docker/)
 
