# Overview
This page provide's an overview of Chris Rowland's contribution to the AESD Final Project

# Video Outline
[video link](https://www.youtube.com/watch?v=HNJj-O3d_6I)
https://www.youtube.com/watch?v=HNJj-O3d_6I

## The video demonstrates:
A look at what the instrument looks like and a discussion of how it works. There is also a demonstration of the instrument being played.

# Challenges
* Parsing the MIDI protocol was challenging. The midi protocol is somewhat complex; the meaning of a byte is determined by the previous bytes, so you can't just read a byte or a set number of bytes, you must keep track of what you received before to determine what the present data means. 
* Bit ops needed to be used in both parsing midi (split the byte into parts, each of which has a different meaning), and also in sending the 12 bit I2c value that the DACs required from a 16 bit int was a bit of a challenge (no pun intended). Lower-level operations, in other words.
* Although it made it a lot easier to build just my package and transfer it to the BeagleBone over SCP as I iterated over testing, it still took a bit more time than compiling and testing locally. Additionally, all the testing required physical hardware powered on and set up, meaning more prep work and limited locations to do the testing in. Can't test the synth at Starbucks, etc.
* There are many cool things I would have like to done, but needed to finish on time, so needed to be disciplined on not having the scope creep and risk having nothing working because of trying to achieve too much in the limited timeframe. Weird issues come up unexpectedly, and soak a lot of time up.


# Lessons Learned
The most important topics I learned from this project were:
* The planning in Sprints was great. I broke it down into chunks and was able to work on one part at a time, and to go through the process in a logical orderly manner. Although I am generally a fan of diving into things, having a set of objectives worked out in this order really helped. I will use this process again (sprints, etc.) even when working alone, to keep myself on track and save stress.
* Bit operations can be challenging, or more generally, working with hardware can be challenging because the manufacturer has a very specific way you need to talk to the device. It seems easy once you've figured it out, but reading the datasheets on things like the I2C Dacs and figuring out which portion of the packets mean what took some time. Just best to budget for that and plan for spending some time on it.