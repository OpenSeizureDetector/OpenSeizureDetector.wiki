# Pebble Smart Watch Version
The (Pebble)[http://getpebble.com] smart watch looks like a very promising candidate to use for an accelerometer based seizure detector.
It has a built in accelerometer, rechargeable battery, bluetooth radio, buzzer and display, which should be plenty for what I need, and it all comes in a wrist watch sized package.

Most importantly the manufacturer provides a software development kit and quite a lot of documentation to allow you to write your own software for the device, so I should be able to port my (arduino proof of concept accelerometer based fit detector)[http://jones139.github.io/OpenSeizureDetector/meta/2014/02/21/Accelerometer_Version/] to the Pebble to be more of a 'production' device.

# Software Development for Pebble
1.  Install the (Pebble SDK)[http://developer.getpebble.com/sdk/] (there is a cloud based sdk too, but I am old fashioned and like to run the compiler on my own computer...).
1.  Install the Pebble App on your Android Phone, and pair it with the Pebble - this is because the installation tool talks to the phone, rather than the pebble directly (I haven't managed to get direct bluetooth comms to the Pebble working).
1.  Create a new project and skelleton app with 'pebble new-project <project name>' - creates a directory structure for the project, and produces a simple demo skeleton app.
1.  Compile it with 'pebble build'
1.  Install to phone with 'pebble install --phone 192.168.1.175'  (the ip address will of course vary - needs to be the ip address of your phone on your local network.


# Progress Update
1.  I have a simple app that collects accelerometer data and displays it to the screen, along with a clock, as shown below. 
![](https://raw.githubusercontent.com/jones139/OpenSeizureDetector/master/pebble_version/screenshot_1.png)

# Next Steps
1.  Get it to collect accelerometer data time series for a specified period (by appending collected samples to a buffer).
2.  Find a suitable FFT library to do fourier transforms (the one in my Arduino version used AVR assembly language so won't work!).
3.  Port the detection logic from the arduino one to this version to see how it works.
4.  Sort out a way of raising alarms - initial version may use an arduino mobile phone because the Pebble SDK is set up to do that.
5.  Try to persuade Benjamin to wear it....