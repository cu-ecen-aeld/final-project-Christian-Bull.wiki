# Overview

This page provide's an overview of Christian Bull's contribution to the AESD Final Project

# Video Outline

See <TODO: insert link to video>

The video demonstrates:

    Setup of buildroot repository
    Assembling target system and connecting moisture sensor
    Reading sensor value and webserver

## Challenges

My most difficult challenge when implementing this project were:

* Setting up the pi from a base buildroot image to work with the sensor turned out to be quite the challenge. There's little documentation on what's needed for the sensor to function. Most examples of similar sensors are using rpi OS or another linux distro such as ubuntu which doesn't require any additional changes.
* Another challenge I underestimated was the complexity of creating an i2c driver from scratch. I ended up pivoting and using the already created i2c driver for my device. Instead I wrote a C program to read data from the sensor and store it locally and a webserver in Go to serve that value to other devices on my network. Which was a nice exposure to using other languages with buildroot.
    
    ...

## Lessons Learned

The most important topics I learned from this project were:

    Lesson 1
    Lesson 2
    ...
