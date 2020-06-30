## Perform a Milestone, RC or GA Release

**NOTE:** This release process uses the [spring-build-conventions](https://github.com/spring-gradle-plugins/spring-build-conventions) Gradle plug-in. 

### Process Overview

1. [Update dependencies](#1-update-dependencies)
2. [Update release version](#2-update-release-version)
3. [Build Locally](#3-build-locally)
4. [Push the release commit](#4-push-the-release-commit)
5. [Tag the release](#5-tag-the-release)
6. [Update to next development version](#6-update-to-next-development-version)
7. [Update Release Notes on GitHub](#7-update-release-notes-on-github)
8. [Close / Create Milestone](#8-close--create-milestone)

### Detailed Steps

#### 1. Update dependencies

- Dependencies are declared in `gradle/dependency-management.gradle`
- Update Spring Framework and Spring Data at a minimum
- Then find dependencies that need updating by running the `update-dependencies.sh` script:
```bash
./scripts/update-dependencies.sh
```
_Prerequisites: The `build` directory has to exist to store the file `build/updates.txt`. This directory gets created when a new build is run, but is not present on a fresh git clone._

#### 2. Update release version
 
- Update the version number in `gradle.properties` for the release, for example, `2.4.0-M1`, `2.4.0-RC1`, `2.3.0.RELEASE` 

#### 3. Build Locally

- Run the build locally with:
```bash
./gradlew check
```

#### 4. Push the release commit
 
- Push the release commit and [Jenkins](https://jenkins.spring.io/job/spring-security-oauth2-boot/) will build and deploy the artifacts
- If you are pushing to Maven Central, then you can get notified when it's uploaded by running the following:
```bash
./scripts/release/wait-for-done.sh 2.3.0.RELEASE
```

#### 5. Tag the release

- Tag the release and then push the tag
```
git tag 2.4.0-RC1
git push origin 2.4.0-RC1
```

#### 6. Update to next development version
 
- Update release version to next `BUILD-SNAPSHOT` version and then push

#### 7. Update Release Notes on GitHub

- Download [the GitHub release notes generator](https://github.com/spring-io/github-release-notes-generator/releases/latest)
```
wget https://github.com/spring-io/github-release-notes-generator/releases/download/v0.0.2/github-release-notes-generator.jar
```

- Generate the release notes
```
java -jar github-release-notes-generator.jar \
    --releasenotes.github.organization=spring-projects \
    --releasenotes.github.repository=spring-security-oauth2-boot \
    $MILESTONE release-notes
```
Note that `$MILESTONE` is something like `2.2.1` or `2.4.0-M1`. This will create a file on your filesystem called `release-notes`.

- Copy the release notes to your clipboard (your mileage may vary with the following command)
```
cat release-notes | xclip -selection clipboard
```

- Create the [release on GitHub](https://github.com/spring-projects/spring-security-oauth2-boot/releases), associate it with the tag, and paste the generated notes

#### 8. Close / Create Milestone

- In [GitHub Milestones](https://github.com/spring-projects/spring-security-oauth2-boot/milestones), 
create a new milestone for the next release version
- Move any open issues from the existing milestone you just released to the new milestone
- Close the milestone for the release.