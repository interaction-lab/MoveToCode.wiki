This is a guide on how to build MoveToCode as a mobile app on your iOS device. You will need to have installed Unity and XCode on your current device in order to follow along.

In Unity, open the MoveToCode Project and navigate to File->Build Settings...

In the Build Settings Menu, select your desired scene from the Scenes in Build section. If your scene does not appear in the suggestions, you can open it manually and then click the "add open scenes" button

Select iOS in the Platform Menu and then click on Build

Open XCode and either select "Open a project or file" in the starting menu or navigate to File->Open...

Navigate to your build file and open it with XCode

Once you have your project on XCode, you will need to adjust a few quick settings in order to build it on an iOS device

Navigate to the Signing and Capabilities menu and select Unity-IPhone as your target
Update the team and bundle identifier for All. You can do this by adding characters to the end of the existing Bundle Identifier.
Enable "automatically manage signing" and select your team, this will also update your Signing Certificate for you
![](https://user-images.githubusercontent.com/15292506/112066709-10b03900-8b24-11eb-952a-ce42faef4ba0.png)

Next, navigate to the UnityFramework target.
In UnityFramework, under the Signing and Capabilities section, update the team for All.
![](https://user-images.githubusercontent.com/15292506/112066715-1279fc80-8b24-11eb-8882-eeaf0ad62dd0.png)

You will also need to add `GameKit.framework` under `UnityFramework`. Image below is after a failed compilation and then correctly adding `GameKit.framework`
![](https://user-images.githubusercontent.com/15292506/112066473-a1d2e000-8b23-11eb-8c0f-4ad5638c3fbe.png)

Now you are ready to build your program on an iOS device! Connect an iOS device to your computer, select the device you want to build on, and run your code! 



If the project builds on your iPhone, but your device is unable to open the application, approve the app by going to settings → general → device management