# OnBotJava or Android Studio?

## My Experience

So in order to start programming for FTC, I needed to download the software required for it. For FTC, you have the choice to program with OnBotjava or Android Studio. I'll go over the pros and cons below. When I first started, I had downloaded Android Studio, but I had no idea how to set it up so I switched to OnBot. I used it for the entirety of my first year of programming. Since I moved to RoadRunner in my second year, I had to switch to Android Studio. Don't worry, this wiki will show examples for OnBot and Android Studio code.

## Pros and Cons

### OnBotJava
Pros:
* It's a website -- No downloads/setup required, easy to access
* Quickly builds the code directly to the robot via WIFI, no need to plug it in
* Code is safely stored directly onto the robot - anyone can access it and work on it, though not at the same time
* Has an option for block coding, if that's what you like
* Can use Vision like OpenCV and TensorFlow

Cons:
* Very Basic, no support for virtual simulators or RoadRunner
* Only one person can access it per robot at a time
* Doesn't show errors and doesn't have a useful auto-fill capability

### Android Studio
Pros:
* Supports RoadRunner - can do more complicated things
* Able to run things like virtual simulators when you don't have access to the physical robot
* Has a smart auto-fill capability and shows errors live

Cons:
* Takes a while to build the code to the robot, whether it's via WIFI or cable
* You need to download and set it up first, as well as the FTC library

## Which Should You Use?
It entirely depends on what you prefer and what your level of programming is. Either way, I recommend still downloading Android Studio and the other required downloads (that will be listed below) so that you are ready to switch if you need access to its benefits. If you are just starting to code, you could use Android Studio to write your code and use the auto-fill to make it easier, maybe run it through the virtual sim if you can (more on that later), then just copy and paste the code into OnBot to build it into the robot. I highly recommend doing this to start.

# Downloads for Android Studio

## Android Studio

To download Android Studio, go [here](https://developer.android.com/studio) and follow the instructions to download it.
![image](https://user-images.githubusercontent.com/80542121/222464039-0ea265b6-f400-40e6-9324-f60c20e212c4.png)

## FTC Robot Controller
You also need to download the [FTC Robot Controller](https://github.com/FIRST-Tech-Challenge/FtcRobotController). This is where you store your code on Android Studio. I will go over how to do that on the next page.

Once you are at the website, you can download the .zip file.
![image](https://user-images.githubusercontent.com/80542121/222479728-084eea56-8cb3-4c9c-a378-5570d754b048.png)

## Virtual Simulator (Optional, but recommended for beginners)

You can also download the [Virtual Simulator](https://github.com/Beta8397/virtual_robot). It is a 2D simulator that you can use to test code before you put it onto the robot. Most of the virtual robots only have the drive wheels, so if you are learning how to program driving or autonomous driving, this would be good for you. If you want to do some practice exercises, I'll have them on a different page. Use the Virtual Simulator for that.

# Setting Up Android Studio

## Setting up the Robot Controller (and Virtual Simulator)

_For every thing in this section, do the same thing for the Virtual Simulator if you are using it._

1. Go to where you downloaded the .zip files. They should be in the "Downloads folder." Extract it.

![image](https://user-images.githubusercontent.com/80542121/222485401-0b610b5b-6550-4dfa-9732-62701200b118.png)

![image](https://user-images.githubusercontent.com/80542121/222485745-917b670d-0dba-46e5-ad5b-dd1b6eb76e20.png)

2. Cut the new folder and paste it into a folder you can find. For windows, put it in one of the "C://" folders.

![image](https://user-images.githubusercontent.com/80542121/222512075-e123fd1f-fc9c-4f59-9e1a-79153cba4e0c.png)

![image](https://user-images.githubusercontent.com/80542121/222512933-21cc679d-9a6e-4420-99e5-0f0212583b4d.png)

_This is an example of where to put it. As long as it's in the Windows(C:) folder, you can put it wherever you want. I'm not sure about Mac._

## Setting up the JDK (I think you only need to do this once)

Once you've done that, open up Android Studio and press "Open".

1. Find the file that you downloaded.

2. Once it opens, click "File" on the top left. Then "Project Structure -> SDK Location," and click the blue link at the bottom.

![image](https://user-images.githubusercontent.com/80542121/222517303-b0cc82dc-7f8a-4f07-8de9-6d67645eaf4d.png)

3. Click the dropdown box next to "Gradle JDK".

4. Click "Download JDK"

5. Just press "Download". It should download version 19 (Note: I actually don't know which version is needed, so if it doesn't work, try version 1.8 or 11)

6. Press OK for everything.

As long as there are no errors, you should be all set to start coding!