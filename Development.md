**SETUP DEV LOCAL ENVIRONMENT**<br/>
<br/>_**Note:** The steps below are illustrated on MacOS. The steps will be the same/similar for Windows or Linux based OSes._
> **Install Docker, Git, Java and Maven**
* Install Docker from https://docs.docker.com/docker-for-mac/install/<br/>
* Increase memory allocated for Docker to an appropriate value (minimum 4GB - recommended 8GB)<br/>
      <br/>&nbsp;&nbsp;&nbsp;<img width="589" alt="image" src="https://user-images.githubusercontent.com/10620142/171439777-87fb419f-d55d-4a6d-9eb7-2863a7b30b07.png">
* Install Java using brew<br/>
  `brew tap AdoptOpenJDK/openjdk`<br/>
  `brew install --cask adoptopenjdk11`<br/>
 
* Install Git - https://git-scm.com/download/mac<br/>
* Install Maven - https://maven.apache.org/download.cgi<br/>
* Set Environment Variables<br/>
   `vi ~/.bash_profile`<br/>
   &nbsp;&nbsp;`export JAVA_HOME=/Library/Java/JavaVirtualMachines/adoptopenjdk-11.jdk/Contents/Home`<br/>
   &nbsp;&nbsp;`export M2_HOME=<maven_install_location>`<br/>
   &nbsp;&nbsp;`export M2=$M2_HOME/bin`<br/>
   &nbsp;&nbsp;`export PATH=$PATH:$JAVA_HOME/bin:$M2_HOME/bin`<br/>
   &nbsp;&nbsp;`export PATH`<br/>
   `source ~/.bash_profile`<br/>
* Validate installs<br/>
   `docker -v`<br/>
   `java -version`<br/>
   `mvn -version`<br/>
   `git --version`<br/><br/>
> **Import Codebase and Build**

**Note:** Steps below require a GitHub account and access to the health360-* repositories (see https://github.com/jazzarran?tab=repositories&q=health360)
* Clone Repositories<br/>
 `git config credential.helper store`<br/>
 `git config --global credential.helper store`<br/>
 `git config --global user.name "your github username"`<br/>
 `git config --global user.password "your github PAT token"`<br/>
 `git clone https://github.com/jazzarran/health360.git`<br/>
 `cd health360`<br/>
 `sh git-clone-all.sh`<br/>

* Build<br/>
 `mvn clean compile` -- compile only --<br/>
 `mvn clean test` -- compile and run unit tests --<br/>
 `mvn clean package` -- build jar artifact --<br/>
 `mvn clean install` -- build image and push to local docker repository --<br/><br/>

> **Run and Validate**<br/>
 
`docker-compose up | down | restart`<br/>
  

  | Access Type | URL |
  | --- | --- |
  | OpenAPI URL (Tenant Service) | http://localhost:8000/tenant-service/swagger-ui.html |
  | OpenAPI URL (Admin Service) | TBD |
  | OpenAPI URL (ADT Service) | TBD |

***
**COMMANDS CHEATSHEET**<br/>
> **DOCKER**<br/>

* Standard<br/> 
  `docker-compose up -d`<br/>
  `docker-compose -f docker-compose-custom.yml up`<br/>
  `docker ps`<br/>
  `docker stop $(docker ps -a -q)`<br/>
  `docker rm $(docker ps -a -q)`<br/>
  `docker system prune -a`<br/> 

* Docker install on Linux<br/>
  `yum update -y`<br/>
  `yum install docker -y`<br/>
  `usermod -aG docker ec2-user`<br/>
  `systemctl enable docker`<br/>
  `service docker start`<br/>
  `service docker status`<br/>
  

