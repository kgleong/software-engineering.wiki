Publishing an app to the Play Store involves the following steps detailed in the **[publishing overview - Android docs](https://developer.android.com/intl/es/tools/publishing/publishing_overview.html)**:

1. Preparing for release
1. Generating a release version
1. Signing the application
1. Publishing

# Preparing for release

* Remove any `Log` calls.
* Configure build settings.
    * Build settings are modified in `<root>/app/build.gradle`:
    * See the section on [Build Settings](#) for details.
* Configure application.
    * Application settings are found in the `AndroidManifest.xml` file.
    * See the section on the [Android Manifest File](#) for details.

# Generating a release version

# Signing the application
This section describes how to sign an app via the command line, as detailed in [signing an app manually](https://developer.android.com/tools/publishing/app-signing.html#signing-manually) in the Android developer docs.

1. **Generate a keystore and key pair if necessary.**
    * `keytool -genkey -v -keystore my-release-key.keystore -alias alias_name -keyalg RSA -keysize 2048 -validity 10000`
        * This command generates a keystore with a single key pair.  Description of the keytool options used above:
            * **genkey**: generates a new private/public key pair.
            * **-v**: use verbose mode.  `keytool` will display all logging.
            * **-keystore**: the location of the keystore file.
            * **-alias**: attaches a name to the key pair being generated that allows the key pair to be retrieved.
            * **-keyalg**: the algorithm used to generate the key pair. Use **RSA**.
            * **-keysize**: size of the each key to be generated, in bits. Use **2048**.
            * **-validity**: lifetime of this key pair in days, after which the key pair will expire.  A validity period of greater than 25 years (9,125 days) is recommended.
    * A **keystore** is a container that stores pairs of public and private keys.
        * These pairs of keys are identified via an **alias**.
        * In Android, signing an app involves embedding the public key for a key pair within a keystore.
        * Signing multiple apps with the same key pair has **[advantages](https://developer.android.com/tools/publishing/app-signing.html#considerations)** and **[disadvantages](http://stackoverflow.com/questions/17637025/possible-benefit-to-signing-different-android-apps-with-different-keystore-alias)**
            * **Advantages**: apps can run in the same process and can share code and data.
            * **Disadvantages**: transferrring ownership of applications can become complicated.
        * This **[StackOverflow answer](http://stackoverflow.com/a/5724912/603960)** contains a good description of keystores and aliases.
1. **Sign the release version of the app**
1. **Align the compressed app**

# Publishing
* [Google Developer Console](https://play.google.com/apps/publish)

# References
* [Publishing overview - Android docs](https://developer.android.com/intl/es/tools/publishing/publishing_overview.html)
