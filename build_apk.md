# Build Kivi APK

## Prep stuff

  * Pull down docker image 
    * <code>docker pull jedie/buildozer
</code>

  * Generate buildozer.spec file
    * <code>docker build -t jedie/buildozer .
</code>

  * Creating certificate for signing
    * <code>keytool -genkey -v -keystore debug.keystore -alias android -keyalg RSA -keysize 2048 -validity 20000
</code>

## Building

  * Build the apk file
    * <code>docker run -v ${PWD}:/buildozer/ -t jedie/buildozer buildozer --verbose android release
</code>

  * sign the apk file
    * <code>jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore debug.keystore bin/yourapkalign.apk android
</code>

  * realign the apk
    * <code>zipalign -v 4 yourapk.apk yourapkalign.apk
</code>

  * install the apk on a phone
    * <code>adb install PingApp-0.1-release-unsigned.apk
</code>