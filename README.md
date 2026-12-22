# my-project

Needs JDK 17+, Node 22.21, Yarn and Gradle.

## First-time setup (run in this folder)
    gradle wrapper --gradle-version 9.10.0-milestone-2
    yarn install

## Run locally
    yarn start
    ./gradlew run        (Windows: gradlew.bat run)

## Push to Git (commit the wrapper files and yarn.lock too)
    git init
    git add .
    git update-index --chmod=+x gradlew
    git commit -m "Initial project structure"

## Jenkins (Manage Jenkins > Tools)
- NodeJS: name "Node-22.21", global npm package: yarn
- Gradle: name "Gradle-9.10-milestone-2"
