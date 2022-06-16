#Technical Specifications
Although the project is not ready to be deployed in an Oculus Quest 2 yet due to performance issues. You can test it either by using the headset only or connected it to a Windows PC (recommended)

## Android (Oculus Quest 2)
- Resolution: Dynamic 1832x1920 per eye
- Frame Rate: During Quizzes and menus oscillates between 72 and 40 while during training it oscillates between 21 and 30 frames per second. 
- Loading Times: 1 to 5 seconds per level

## Windows (Oculus Link) 
Tested on a 3070, 10900k 16 gb of ram

- Resolution: Native 1832x1920 per eye
- Frame Rate: Consistent 72 fps
- Loading Times < 1 second

## Building
To Build the application for Oculus Quest 2 or Windows:

- Go to Build Settings
- Select the Platform you want to build to
- Press Switch Platform
- Select Build And Run
- Select the location to save the APK or exe file (very important)
- Thats it


There are no extra steps to make it available for any platform. Though it is recommended to play the project through the oculus link you can test it on both platforms.

PD: When running the project on windows, the Hand Tracking 2.0 does not work since the Android Manifest only runs when it is directly deployed to the quest.