### NOTE: Steps recommended to take before building your project:

* Configure dlls in Unity (see solutions 2 and 3 below)
* Update pods to newest version if you are building for iOS

### Issue 1: pods install creates an error message as below

`pod install output:`

`Analyzing dependencies`
`[!] CocoaPods could not find compatible versions for pod "FBSDKCoreKit":`
  `In Podfile:`
    `FBSDKCoreKit (~> 14.0)`

`None of your spec sources contain a spec satisfying the dependency: FBSDKCoreKit (~> 14.0)`


Solution:

Update pods - reference: https://stackoverflow.com/questions/67134352/cocoapods-could-not-find-compatible-versions-for-pod-fbsdkcorekit

### Issue 2: dlls misconfiguration

Potential error messages you may see while trying to build:

`Exception: Unity.IL2CPP.Building.BuilderFailedException: /Applications/2020.3.24f1/PlaybackEngines/AndroidPlayer/NDK/toolchains/llvm/prebuilt/darwin-x86_64/bin/clang++ @"/var/folders/mn/hy9q4vf566g704xmjmwqlxxm0000gn/T/tmpvYkXj8.tmp" -o`

![image](https://user-images.githubusercontent.com/31426047/178423281-5ea6af32-cfd9-480d-800c-7f20ceb79cda.png)

Solution:

This is an indication of mis-configuration of dlls in Unity. When Unity SDK is imported into Unity, unfortunately Unity reconfigures all dlls to 'All Platforms' and this causes an issue when building on a particular platform.
The way to resolve this, is to reconfigure the dlls. You will find them in Unity under FacebookSDK -> Plugins and all the dlls are under their various platform folders such as Android / Canvas / Editor / iOS etc.
Click on them and an inspector will appear (attached screenshot). The example attached shows the configuration for an Android dll. Uncheck All Platforms (if needed) and select Android. Do the same for the rest:

* Android.DLL to Android platform
* IOS Dll to iOS platform
* Canavs to webgl

![Screenshot 2022-07-12 at 9 23 21 AM](https://user-images.githubusercontent.com/31426047/178422692-a7b764e2-1ae0-4d9b-bea4-ce47e72cb1d8.png)

### Issue 3: Multiple plugins found for windows x86 / x64

![image](https://user-images.githubusercontent.com/31426047/178423437-2c6d69bf-57ca-4e73-839e-388671b3e9d5.png)

Solution:

A clean way to resolve this if you are not building for windows platform, is to delete the irrelevant windows dlls or either one folder (x86/x64) if you do not require them. If you need both, then do the same as solution #2 above for each windows dll and set them to as below for both x86 / x64 dlls. 

![Screenshot 2022-07-12 at 9 37 04 AM](https://user-images.githubusercontent.com/31426047/178423525-29aae66f-d357-4dc2-8d93-49046e100625.png)

![Screenshot 2022-07-12 at 9 37 12 AM](https://user-images.githubusercontent.com/31426047/178423603-8ecbde61-d642-4a41-95d6-9e13f7c3fd03.png)

### Issue 4: New Input System (Unknown issue in UnitySDK v14)

Error in Unity console log:
`InvalidOperationException: You are trying to read Input using the UnityEngine.Input class, but you have switched active Input handling to Input System package in Player Settings. UnityEngine.EventSystems.BaseInput.GetButtonDown (System.String buttonName) (at [...]/Runtime/EventSystem/InputModules/BaseInput.cs:126) UnityEngine.EventSystems.StandaloneInputModule.ShouldActivateModule () (at [...]/Runtime/EventSystem/InputModules/StandaloneInputModule.cs:229) UnityEngine.EventSystems.EventSystem.Update () (at [...]/Runtime/EventSystem/EventSystem.cs:358)`

Solution:

If you want to use the new Input System in your Unity Game and our UnitySDK, you need to set the Active Input Handling to BOTH. This is because UnitySDK v14 requires the old input manager. This issue will be fixed in the next version.

![Screenshot 2022-07-12 at 2 30 33 PM](https://user-images.githubusercontent.com/31426047/178423739-b733885f-a610-44bb-abdb-8620d71f3fa4.png)





