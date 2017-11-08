
1.  _Clone_ the Repository: [Emp3-Android](https://github.com/missioncommand/emp3-android) and follow building instructions

1. _Change_ the version of EMP3-Android. Located in the **gradle.properties** (i.e. version=3.0.5-SNAPSHOT)

1. _Run_ `./gradlew clean build publisToMavenLocal` to create a local version of EMP3-android

1. _Change_  the property **version_emp3Android** to the version you published to maven in your emp3-android-examples Repository main **build.gradle** file