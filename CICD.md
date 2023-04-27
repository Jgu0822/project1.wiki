## ♾️ CICD
![CICD_CICD](https://user-images.githubusercontent.com/116870666/234733352-4b45a939-9a59-4032-93e3-5a64f2d34c80.png)
- CI/CD는 애플리케이션 개발단계를 자동화하여 <br>
애플리케이션을 더욱 짧은 주기로 고객에게 제공하는 방법입니다. 

- CI/CD의 기본 개념<br>
✅ CI(Continuous Integration)   :  지속적인 통합<br>
✅ CD(Continuous Delivery)  :  지속적인 제공, 지속적인 배포<br>

- 프로젝트를 수정시 **배포**가 되도록 구성하였습니다.

## code
<details>
<summary>application.yml</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
![intellj_cicd_ppt_7](https://user-images.githubusercontent.com/116870666/234733720-beb0ca09-528b-4067-a639-d29c683b0019.jpg)
```
datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://엔드포인트:3306/project1
    username: admin
    password: 비밀번호
```
</details>

<details>
<summary>appspec.yml</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
![intellj_cicd_ppt_8](https://user-images.githubusercontent.com/116870666/234733749-44a27987-0537-4c5b-b411-ff458d77b4bc.jpg)
```
version: 0.0
os: linux

files:
  - source: /
    destination: /home/ec2-user/omwp/
permissions:
  - object: /home/ec2-user/omwp/
    owner: ec2-user
    group: ec2-user
    mode: 755

hooks:
  AfterInstall:
    - location: scripts/deploy.sh
      timeout: 60
      runas: ec2-user
```
</details>

<details>
<summary>deploy.sh</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
![intellj_cicd_ppt_6](https://user-images.githubusercontent.com/116870666/234733771-b5c55399-24de-44da-8eb7-89247857a8e5.jpg)
```
#!/usr/bin/env bash

REPOSITORY=/home/ec2-user/omwp
cd $REPOSITORY

APP_NAME=cicdex
JAR_NAME=$(ls $REPOSITORY/build/libs/ | grep 'SNAPSHOT.jar' | tail -n 1)
JAR_PATH=$REPOSITORY/build/libs/$JAR_NAME

CURRENT_PID=$(pgrep -f $APP_NAME)

if [ -z $CURRENT_PID ]
then
  echo "> 종료할 것 없 음."
else
  echo "> kill -9 $CURRENT_PID"
  kill -15 $CURRENT_PID
  sleep 5
fi

echo "> $JAR_PATH 배포"
nohup java -jar $JAR_PATH > /dev/null 2> /dev/null < /dev/null &
```
</details>

<details>
<summary>deploy.yml</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
![intellj_cicd_ppt_5](https://user-images.githubusercontent.com/116870666/234733807-1d8169c5-6cd5-4037-b0fc-b80508f26107.jpg)
```
# This is a basic workflow to help you  get started with Actions
name: Build and Deploy Spring Boot to AWS EC2

on:
  push:
    branches: [ master ]

env:
  PROJECT_NAME: ${{ secrets.PROJECT_NAME }}
  BUCKET_NAME: ${{ secrets.BUCKET_NAME }}
  CODE_DEPLOY_APP_NAME: ${{ secrets.CODE_DEPLOY_APP_NAME }}
  DEPLOYMENT_GROUP_NAME: ${{ secrets.DEPLOYMENT_GROUP_NAME }}

permissions: write-all

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v2

      #      - name: Setup Java JDK 11
      - name: Setup Java JDK 11
        uses: actions/setup-java@v1
        with:
          #          java-version: 11
          java-version: 11

      - name: Setup MySQL
        uses: samin/mysql-action@v1
        with:
          character set server: 'utf8'
          mysql database:  ${{ secrets.RDS_DATABASES }}
          mysql user: ${{ secrets.MYSQL_USER }}
          mysql password: ${{ secrets.MYSQL_PASSWORD }} # github Secret 탭에서 설정하세요!


      - name: Grant execute permission for gradlew
        run: chmod +x ./gradlew
        shell: bash


      - name: Build with Gradle
        run: ./gradlew build
        shell: bash


      - name: Make Zip File
        run: zip -qq -r ./$GITHUB_SHA.zip .
        shell: bash

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.ACESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.PASSWORD_ACESS_KEY_ID }}
          aws-region: ap-northeast-2

      - name: Upload to S3
        run: aws s3 cp --region ap-northeast-2 ./$GITHUB_SHA.zip s3://$BUCKET_NAME/$PROJECT_NAME/$GITHUB_SHA.zip

      - name: Code Deploy
        run: aws deploy create-deployment --application-name $CODE_DEPLOY_APP_NAME --deployment-config-name CodeDeployDefault.OneAtATime --deployment-group-name $DEPLOYMENT_GROUP_NAME --s3-location bucket=$BUCKET_NAME,bundleType=zip,key=$PROJECT_NAME/$GITHUB_SHA.zip
```
</details>