## Issue 1: Gradle build fail with Unity 2019 

Generate a custom build.gradle on Unity (more information here: https://docs.unity3d.com/Manual/android-gradle-overview.html). Inside baseProjectTemplate.gradle file, change the version of the classpath to 'com.android.tools.build:gradle:3.5.4' and update unity gradle tool path to gradle 5.4.1.

This could be done by checking the Custom Base Gradle Template under Build Settings -> Player Settings -> Publishing Settings
![image](https://user-images.githubusercontent.com/31426047/193209587-cf5214bd-1c5f-45ae-b7d5-25da29d5d668.png)

## Issue 2: Cocoapods installation failure

![image](https://user-images.githubusercontent.com/31426047/192959437-ee72dca4-6a66-49d9-b12c-fe8f88960c47.png)
1. Trigger XCode build from Unity
2. Wait for Unity console complain and show error
3. Go into build folder and do pod update
4. Open Unity-iPhone.xcworkspace