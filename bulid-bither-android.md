### Bulid bither-android

To get started, ensure you have the latest JDK and Android SDK installed . 

You must configure the path of JDK and Android SDK. 

    export ANDROID_HOME=../Documents/android-sdk-macosx
    export PATH=$ANDROID_HOME/build-tools/19.1.0:$ANDROID_HOME/platform-tools:$PATH

Make sure com.android.support .

    Open Android Studio -> Tools -> Android -> SDK Manager.
    Make sure Extras/Android Support Repository and Extras/Android Support Library are checked.
    Click Install packages and wait util the packages are installed successfully.

We use Gradle(1.10) compilation our project .

    Gradle: http://www.gradle.org/downloads

You must use gradle (v1.10)

Now try running one of the example apps:

    cd ../bither-android 
    gradle assembleDebug

You will get apk from ../bither-android/build/outputs/apk/bither-android-debug.apk

### Run bither-android in Android Studio

If you want to modify the our code .  You can use Android Studio 

     Android Studio : https://developer.android.com/sdk/installing/studio.html

Set  JDK and SDK Location  of Android Studio .

      File->Project Structure into Project Structure->SDK Location-> JDK location
      File->Project Structure into Project Structure->SDK Location->Android SDK location

Set Gradle of Android Studio

     Preferences->Gradle->Use Local gradle distribution

You can  import project 

     File->Import Project  , Select  "bither-android" in the dir 



