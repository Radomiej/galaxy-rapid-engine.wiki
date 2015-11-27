Instalation guide

1. This is start build.gradle where we import all necesary dependencies.

```gradle
allprojects {
    apply plugin: "eclipse"
    apply plugin: "idea"

    version = '1.0'
    ext {
        appName = "BallsCrasher"
        gdxVersion = '1.7.0'
        roboVMVersion = '1.8.0'
        box2DLightsVersion = '1.4'
        ashleyVersion = '1.6.0'
        aiVersion = '1.6.0'
        galaxyRapidVersion = '0.2.1-SNAPSHOT'
        galaxyNetworkVersion = '0.5.0-SNAPSHOT'
    }

    repositories {
        mavenCentral()
		mavenLocal()
        maven { url "https://oss.sonatype.org/content/repositories/snapshots/" }
        maven { url "https://oss.sonatype.org/content/repositories/releases/" }
        maven { url "http://maven.ra-studio.ovh/" }
    }
}

project(":desktop") {
    apply plugin: "java"


    dependencies {
        compile project(":core")
        compile "com.badlogicgames.gdx:gdx-backend-lwjgl:$gdxVersion"
        compile "com.badlogicgames.gdx:gdx-platform:$gdxVersion:natives-desktop"
        compile "com.badlogicgames.gdx:gdx-box2d-platform:$gdxVersion:natives-desktop"
    }
}

project(":android") {
    apply plugin: "android"

    configurations { natives }

    dependencies {
        compile project(":core")
        compile "com.badlogicgames.gdx:gdx-backend-android:$gdxVersion"
        natives "com.badlogicgames.gdx:gdx-platform:$gdxVersion:natives-armeabi"
        natives "com.badlogicgames.gdx:gdx-platform:$gdxVersion:natives-armeabi-v7a"
        natives "com.badlogicgames.gdx:gdx-platform:$gdxVersion:natives-x86"
        compile "com.badlogicgames.gdx:gdx-box2d:$gdxVersion"
        natives "com.badlogicgames.gdx:gdx-box2d-platform:$gdxVersion:natives-armeabi"
        natives "com.badlogicgames.gdx:gdx-box2d-platform:$gdxVersion:natives-armeabi-v7a"
        natives "com.badlogicgames.gdx:gdx-box2d-platform:$gdxVersion:natives-x86"
    }
}

project(":ios") {
    apply plugin: "java"
    apply plugin: "robovm"


    dependencies {
        compile project(":core")
        compile "org.robovm:robovm-rt:$roboVMVersion"
        compile "org.robovm:robovm-cocoatouch:$roboVMVersion"
        compile "com.badlogicgames.gdx:gdx-backend-robovm:$gdxVersion"
        compile "com.badlogicgames.gdx:gdx-platform:$gdxVersion:natives-ios"
        compile "com.badlogicgames.gdx:gdx-box2d-platform:$gdxVersion:natives-ios"
    }
}

project(":html") {
    apply plugin: "gwt"
    apply plugin: "war"


    dependencies {
        compile project(":core")
        compile "com.badlogicgames.gdx:gdx-backend-gwt:$gdxVersion"
        compile "com.badlogicgames.gdx:gdx:$gdxVersion:sources"
        compile "com.badlogicgames.gdx:gdx-backend-gwt:$gdxVersion:sources"
        compile "com.badlogicgames.gdx:gdx-box2d:$gdxVersion:sources"
        compile "com.badlogicgames.gdx:gdx-box2d-gwt:$gdxVersion:sources"
        compile "com.kotcrab.vis:vis-ui:0.9.1:sources"
        compile "net.mostlyoriginal.artemis-odb:contrib-core:1.1.0:sources"
        compile "net.mostlyoriginal.artemis-odb:contrib-eventbus:1.1.0:sources"
        compile "net.onedaybeard.artemis:artemis-odb-gwt:1.2.0"
        compile "net.onedaybeard.artemis:artemis-odb-gwt:1.2.0:sources"
        compile "net.onedaybeard.artemis:artemis-odb:1.2.0:sources"
        compile "spine-libgdx-external:spine-libgdx-external:1.0.0:sources"
        compile group: "galaxy.rapid", name: "galaxy-rapid-engine", version: "$galaxyRapidVersion", classifier: "sources" , changing: true
        compile group: "galaxy.rapid", name: "galaxy-rapid-network", version: "$galaxyNetworkVersion", classifier: "sources" , changing: true
        
        
    }
}

project(":core") {
    apply plugin: "java"


    dependencies {
        compile "com.badlogicgames.gdx:gdx:$gdxVersion"
        compile "com.badlogicgames.gdx:gdx-box2d:$gdxVersion"
        compile "net.onedaybeard.artemis:artemis-odb:1.2.0"
        compile "com.kotcrab.vis:vis-ui:0.9.1"
        compile "spine-libgdx-external:spine-libgdx-external:1.0.0"
        compile "net.mostlyoriginal.artemis-odb:contrib-core:1.1.0"
        compile "net.mostlyoriginal.artemis-odb:contrib-eventbus:1.1.0"
        compile group: "galaxy.rapid", name: "galaxy-rapid-engine", version: "$galaxyRapidVersion", changing: true
        compile group: "galaxy.rapid", name: "galaxy-rapid-network", version: "$galaxyNetworkVersion", changing: true
    }
}

```

In rapid-engine we use some external dependencies which we must add to our libgdx project. This are:
* vis-ui: **0.9.1**
* spine-libgdx-external: **1.0.0** (in feature move to internal part of engine)
* contrib-core: **1.1.0**
* contrib-eventbus: **1.1.0**
* galaxy-rapid-network: **0.5.0-SNAPSHOT**

*Some modules in rapid-engine like multiplayer and download isn`t available on GWT.
**Support for GWT is experimental on this moment.