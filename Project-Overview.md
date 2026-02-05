Project Overview page for Christian's ECEA-5307 final project

# Overview

This project will utilize Capacitive Soil Moisture Sensors connected to a raspberry pi to monitor the soil moisture for indoor plants. With the variable weather and humidity here in the front range of Colorado, caring for fickle house plants can be a challenge at times. Utilizing soil moisture sensors to track data and set reminders when and how much to water certain house plants sounds like a fun challenge that utilizes a lot of the topics and technologies we've covered in the content of this course. 


<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/5e8bc408-2ada-4b53-a4f4-1f4c4b9f9a14" />

* note - each component already has labeling on the component itself

<img width="700" alt="image" src="https://github.com/user-attachments/assets/59b4160f-9b49-43be-8d06-763d2e2491c8" />

# Target Build System

Buildroot will be the target build system used for this project.

# Hardware Platform

I have a Raspberry Pi 4b that I'll utilize for this project. While a much lower spec SBC would be more than enough for this use case I'll utilize the hardware I already own.

Full hardware list:
* ADS1115
* Capacitive Soil Moisture Sensor (TL555)
* Raspberry Pi 4b

# Open Source Projects Used

TBD: On any additional open source projects that will be utilized.

# Previously Discussed Content

This project will utilize the following content discussed in this course specialization:
* Buildroot
* Threading
* Socket servers
* Time/sleep
* Char Device Drivers

# New Content

TBD: No new content is anticipated in this project

Edit:
Using buildroot to create an image for an RPI is introducting a few additional topics. Primarily related to ensuring certain device drivers/firmware is present in the image to handle the specifics of a raspberry pi.

# Shared Material

N/A

# Source Code Organization

Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-Christian-Bull

Capacitive Soil Moisture Sensor driver code will be hosted in in a repository at https://github.com/Christian-Bull/soil-moisture-sensor

# Team project members:

Christian Bull

# Schedule Page
https://github.com/users/Christian-Bull/projects/3