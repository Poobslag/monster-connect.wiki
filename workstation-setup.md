# Opening and Running the Monster Connect project for the first time

If you want to tinker with the project locally, you just need to run Godot and tell it where the game files are. Here is what you need to get started:

1. Install Godot. You'll need the latest stable version, available through [their website](https://godotengine.org/download/) or through [Steam](https://store.steampowered.com/app/404790/Godot_Engine/).

1. Download the Monster Connect source code. You can [download a Zip file](https://github.com/Poobslag/monster-connect/archive/refs/heads/main.zip) or clone the repo through Git: `https://github.com/Poobslag/monster-connect.git`

1. Launch Godot.

1. Add the Monster Connect project to the Godot Project Manager. In Godot's Project Manager, click `Import` and locate Monster Connect's `project/project.godot` file, or `.zip` file.

1. Open the Monster Connect project. Select the `Monster Connect` project and click `Edit`.

1. The project should take a few seconds to open. To run the game, click the play button in the upper right corner.

**You're done!**

# Building and releasing Monster Connect

To build and release, you'll need to configure the command line scripts.

1. Install [Gnu On Windows](https://github.com/bmatzelle/gow/releases). Monster Connect's release scripts depend on the unix `zip` command, which must be available on your path. Other 'unix on windows' solutions such as Cygwin should work fine as well.
1. Update your Rcedit path:

 * In the Godot editor, navigate to Editor -> Editor Settings.
 * In the Editor Settings window, navigate to Export -> Windows and set the Rcedit path.
   * Windows: `C:/Program Files/rcedit/rcedit-x64.exe`
1. Generate your build.properties:
 * Copy `config/build.properties.template` to `config/build.properties`.
 * Populate the settings.

## Exporting to Android

### Installation

The steps in the Godot documentation for [Exporting for Android](https://docs.godotengine.org/en/stable/getting_started/workflow/export/exporting_for_android.html) go through these same steps.

1. Install an OpenJDK. You can install Eclipse Temurin, the open source Java SE build based upon OpenJDK from [adoptium.net](https://adoptium.net/temurin/releases/?version=21).

2. Download and install the Android SDK. The SDK can be launched from the Android Studio launcher under `Configure > SDK Manager`.

### Create a debug keystore and release keystore

Exporting to android requires the creation of certificates and keystore files which are stored in a `/secrets` folder. This folder contains keystores and passwords and cannot be kept in version control.

1. Generate a debug keystore (if you do not have one):
    ```
    keytool -genkeypair \
     -keystore secrets/debug.keystore -keyalg RSA -validity 9999 \
     -alias android -keypass android \
     -storepass android \
     -dname "CN=Android Debug,O=Android,C=US"
    ```
1. Generate a release keystore:
    ```
    keytool -genkey -v \
      -keystore secrets/release.keystore -keyalg RSA -keysize 2048 -validity 10000 \
      -alias poobslag
    ```
    For the keystore properties, I used `CN=Aaron Pieper, OU=Poobslag Software, O=Poobslag Software, L=Clifton, ST=VA, C=US`. You will be prompted to create a new password. Make this a long, complex password. A malicious actor with the password could sign unauthorized and modified versions of Monster Connect.

1. Create a `secrets/android.properties` file:
    ```properties
    ANDROID_KEYSTORE_RELEASE_USER=<keystore-user>
    ANDROID_KEYSTORE_RELEASE_PASSWORD=<keystore-password>
    ```
    This file is not used by any scripts, but ensures you don't forget the user or password.

### Setting it up in Godot

Exporting to Android requires setting the Android SDK path in the Godot editor.

  * In the Godot editor, navigate to Editor -> Editor Settings.
  * In the Editor Settings window, navigate to Export -> Android and set the Android Sdk path.
    * Windows: `c:/Users/<username>/AppData/Local/Android/Sdk`
  * In the Editor Settings window, navigate to Export -> Android and set the Debug Keystore, Debug Keystore Pass and Debug Keystore User.
    * Debug Keystore: `<project-dir>/secrets/debug.keystore`
    * Debug Keystore Pass: `android`
    * Debug Keystore User: `android`
  * In the Godot editor, navigate to Project -> Export -> Android -> Keystore and set the Release, Release User and Release Password.
    * Release: `<project-dir>/secrets/release.keystore`
    * Release User: `<keystore-user>`
    * Release Pass: `<keystore-password>`


# VMware

VMware does not support Vulkan. To run Monster Connect in a VMware Ubuntu guest, use the Compatibility (OpenGL 3.3) renderer:

```bash
./monster-connect-linux-v0.01 --rendering-driver opengl3
```