# Robot Vision, more than just looking at robots
>“The most pathetic person in the world is some one who has sight but no vision.”
>― Helen Keller

Writing vision code is like teaching a robot to love; it's a slow and delicate process that will end either in heartbreak, your death, both, or a successful product. If you still wish to proceed, read the rest of this document.

## A short introduction to OpenCV

Turn back, sinners.

## A slightly longer introduction to OpenCV

OpenCV is a library included with WPILib (As of 2017. Who knows what dark events transpire after I die?) that allows for using cameras and doing image processing. It is written in C++, but you will use a Java version. Google OpenCV and take a look. Here are the docs: http://docs.opencv.org/

## Get a GRIP

If you've taken a look through the OpenCV stuff, you may feel a bit overwhelmed. Luckily for you, we have a different way to be overwhelmed. Introducing: GRIP (Graphically Represented Image Processing). Check out their page here: https://github.com/WPIRoboticsProjects/GRIP

GRIP is a program that allows you to design OpenCV programs with drag-and-drop blocks. It's quite nice.

When you make a GRIP Program, use it to generate a class; this will be a mountain of poorly formatted code that you should not mess with unless you are good with OpenCV. There may be one thing you want to do that will require changing the code, which is drawing bounding boxes around contours, but I will show you my solution in the Vision Conventions page.

## Using vision

Once you have your GRIP Pipeline, you should take note of one method in particular: the process(Mat source) method. 'Mat' means matrix, and it represents an image. At the end of the process method, do what you will with the image; to maintain generality, I am going to reference "Image Data" and assume you are storing it in some array somewhere.

The vision code is very computationally expensive. You cannot have it constantly running like a normal subsystem. You need it to run on a request system. Make a vision subsystem that contains an instance of the GRIP Pipeline. Write a method that updates your image data array by calling the process method, and have that be the only interface to the vision from the rest of the robot. Synchronize that method, or you're going to have a bad time.