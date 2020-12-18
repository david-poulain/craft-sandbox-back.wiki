#############################################################################################################################################
# Include file 
# Load all instance variables
#############################################################################################################################################
 
include:
  - project: 'mobypic-ap22573/cicd'
    file: '.gitlab-ci-variables.yml'

#############################################################################################################################################
# Use Maven jdk 8 as default image 
# see all available images https://collaborate.mobypic.dev.echonet/mobypic-ap22573/wiki-mobypic/wikis/Liste-des-outils-CI-et-CD-disponibles
#############################################################################################################################################
image: $CI_REGISTRY/docker/maven:3.5-jdk-8-alpine

 

#############################################################################################################################################
# Define all variables
# see https://collaborate.mobypic.dev.echonet/mobypic-ap22573/wiki-mobypic/wikis/variables
#############################################################################################################################################

variables:
  DEPLOY_VERSION: "1.0.0-SNAPSHOT"
  VERSION_KUBE: "1.0.0"
  #####################################################################################
  # Define all maven jvm options
  ######################################################################################

  MAVEN_OPTS: "-Dmaven.repo.local=.m2/repository 
  -Dorg.slf4j.simpleLogger.log.org.apache.maven.cli.transfer.Slf4jMavenTransferListener=WARN 
  -Dorg.slf4j.simpleLogger.showDateTime=true 
  -Djava.awt.headless=true"
  
  ######################################################################################
  # Define all maven command options
  # see https://maven.apache.org/ref/3.5.0/maven-embedder/cli.html
  ######################################################################################

  MAVEN_CLI_OPTS: "-s .m2/settings.xml
  -Pcloud
  --batch-mode
  --errors
  --fail-at-end
  --show-version
  -DinstallAtEnd=true 
  -DdeployAtEnd=true"

#############################################################################################################################################
# Define all stages needed
# see https://docs.gitlab.com/ee/ci/yaml/#stages
#############################################################################################################################################

stages:
  - Build
  - Tests
  - Package
  - Qualimetry
  - Dokerize-cloud
  - Deploy-to-kube

  
#############################################################################################################################################
# Cache downloaded dependencies and plugins between builds.
# To keep cache across branches add 'key: "$CI_JOB_REF_NAME"'
# see https://collaborate.mobypic.dev.echonet/mobypic-ap22573/wiki-mobypic/wikis/cache-vs-artifacts
#############################################################################################################################################

cache:
  paths:
    - .m2/repository
    - bookstore-back-application/target/
    - bookstore-back-ara/target/
    - bookstore-back-domain/target/
    - bookstore-back-exposition/target/
    - bookstore-back-infrastructure/target/
    - bookstore-back-libertycore/target/
    - bookstore-back-package/target/
    - bookstore-batch/target/
  # keep cache across branch
  key: "$CI_BUILD_REF_NAME"

#############################################################################################################################################
# This will only validate and compile stuff and run e.g. maven-enforcer-plugin.
# Because some enforcer rules might check dependency convergence and class duplications
# we use `test-compile` here instead of `validate`, so the correct classpath is picked up.
#############################################################################################################################################


maven:
  stage: Build
  script:
    - mvn $MAVEN_CLI_OPTS test-compile
  allow_failure: false
  when: manual
  
#############################################################################################################################################
# Run `verify`.
# See https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html
#############################################################################################################################################
junit:
  stage: Tests
  dependencies:
    - maven
  script:
    - mvn ${MAVEN_CLI_OPTS} verify -P with-coverage
    - mvn ${MAVEN_CLI_OPTS} validate -P aggregate-coverage
  allow_failure: false
  artifacts:
    paths:
      - "target/site/jacoco*"
      - "*/target/site/jacoco*"
      - "*/*/target/site/jacoco*"
      - "target/*-reports/"
      - "*/target/*-reports/"
      - "*/*/target/*-reports/"
    reports:
      junit:
        - "target/*-reports/TEST-*.xml"
        - "*/target/*-reports/TEST-*.xml"
        - "*/*/target/*-reports/TEST-*.xml"

#############################################################################################################################################
# Run 'Sonar analysis'
# - Set Sonar URL and Token in CI/CD variables
# - Get coverage metric from Sonarqube to display it in job result
#############################################################################################################################################
sonar:
  stage: Qualimetry
  dependencies:
    - junit
  script:
    - mvn $MAVEN_CLI_OPTS enforcer:display-info -P dev
    - mvn verify sonar:sonar $MAVEN_CLI_OPTS -Dsonar.host.url=$SONAR_URL -Dsonar.login=$SONAR_TOKEN -P dev -V -Drun.jvmArguments="-Dspring.profiles.active=H2"
    - 'curl -k -u $USER_CI:$USER_CI_PASSWORD "$SONAR_URL/api/badges/measure?key=$GROUP_ID:$ARTIFACT_ID&metric=coverage"'
  allow_failure: true
  coverage: '/[0-9]{0,3}.[0,9]%/'

#############################################################################################################################################
# Deploy release version on Artifactory
#############################################################################################################################################
artifactory-maven-release:
  stage: Package
  script:
    - echo $DEPLOY_FILE_REPOSITORY_URL
    - mvn $MAVEN_CLI_OPTS -Pcloud -DskipTests=true -DskipITs=true clean package
    - mvn $MAVEN_CLI_OPTS -Pcloud -DskipTests=true -DskipITs=true -DdeployFileRepositoryUrl=$DEPLOY_FILE_REPOSITORY_URL deploy



#############################################################################################################################################
# Build docker image 
# - Use Kaniko's imagef
# - Create ca-certificates.crt with destination registry certs (ex: ngc02)
# - Create config.json with registry credential
# - Build docker image and push on specified registry (IBM CLOUD PUBIC)
# see https://docs.gitlab.com/ee/ci/docker/using_kaniko.html
#############################################################################################################################################
ibm-public-dockerize:
  stage: Dokerize-cloud
  image:
    name: $CI_REGISTRY/docker/kaniko-project/executor:debug-v0.10.0
    entrypoint: ["/busybox/sh", "-c"]
  variables:
    BASEIMG: 'openjdk:8-jdk-alpine'
  script:
    - export http_proxy="http://$USER_PROXY:$USER_PROXY_PASSWORD@ncproxy:8080"
    - export https_proxy="http://$USER_PROXY:$USER_PROXY_PASSWORD@ncproxy:8080"
    - echo "$IBM_PUBLIC_CA_CERT" > /kaniko/ssl/certs/ca-certificates.crt
    - echo "{\"auths\":{ \"$IBM_PUBLIC_REGISTRY\":{\"username\":\"$IBM_PUBLIC_SERVICE_ACCOUNT\",\"password\":\"$IBM_PUBLIC_SERVICE_ACCOUNT_PASSWORD\"}}}" > /kaniko/.docker/config.json
    - /kaniko/executor --skip-tls-verify --insecure --context $CI_PROJECT_DIR --dockerfile $CI_PROJECT_DIR/Dockerfile --build-arg VERSION=$DEPLOY_VERSION --build-arg CI_REGISTRY=$IBM_PUBLIC_REGISTRY/ns00ei000054 --build-arg ARTIFACTORY_URL=$ARTIFACTORY_URL --build-arg HTTP_AUTH=$HTTP_AUTH --destination $IBM_PUBLIC_REGISTRY/ns00ei000054/bookstore-back:$VERSION_KUBE




#############################################################################################################################################
# Deploy app on Kubernetes (IBM CLOUD PUBIC)
# - Use kubectl_cli image
# - Apply all yaml needed
# - Wait until app is up
#############################################################################################################################################
deploy-to-kube:
  stage: Deploy-to-kube
  image: $CI_REGISTRY/docker/kubectl_cli:v1.11.1
  script:
    - export http_proxy="http://$USER_PROXY:$USER_PROXY_PASSWORD@ncproxy:8080"
    - export https_proxy="http://$USER_PROXY:$USER_PROXY_PASSWORD@ncproxy:8080"
    - kubectl get pods
    - kubectl apply -f bookstore-back-cloud-deployment/bookstore-back-cm-dev.yml
    - kubectl delete -f bookstore-back-cloud-deployment/bookstore-pgadmin-deployment.yml --ignore-not-found
    - kubectl apply -f bookstore-back-cloud-deployment/bookstore-pgadmin-deployment.yml
    - kubectl apply -f bookstore-back-cloud-deployment/bookstore-pgadmin-service.yml
    - kubectl apply -f bookstore-back-cloud-deployment/bookstore-pgadmin-ingress.yml
    - sleep 20
    - kubectl get pods
    - kubectl get ep
    - kubectl get cm
    - kubectl get rs

  environment: development
