# Welcome to the PiUserSpaceAudio wiki!

## Update 2025/04/27:
Gave it a try on a Pi Zero 2.  I may dig further another day, but got some disappointing results. I did reduce the memory allocation of my looper to fit into the smaller memory constraint. The device passed audio with some crackly noises. I'm assuming that means that the processor isn't quite keeping up but I didn't look at it closely because a bigger problem was that something seemed to be wrong with MIDI.  The interfaces were found, but the usual sysex messages didn't result in my controller being identified.  For now, I'll stick with the Pi 4, but I've got to believe that a 1GHz quad-core A53 should be capable of doing the job.

## Update 2025/04/26:
Been playing around with this code on the Pi4 + PiSound.  The code still needs more filling out and better handling of other hardware, but the basic functional necessities are starting to work right.  The current code runs my looper reliably and always processing sample pairs as soon as they become available.

pusa_execute_in_rt() has been added to all the RT thread to run completely without locks.  Normal threads avoid contention via a lock.  The process that obtains the lock is able to queue a single function to be executed on the RT thread.  That function needs to obey the rules of operating in the RT context.

Other recent clean-ups are to only set allowed CPUs for main thread and to mlock memory to prevent paging.  While infrequent, the looper was sometimes paging and that caused unwanted delays in execution of the RT thread.  The implication of this is that you need to be careful about how big the final application is because it is going to lock itself into memory and that memory will not be available for anything else.

## Original Readme:
The purpose of this project is to create a user space framework for
real-time audio processing.  While Linux kernel audio drivers are
standard and overall very good.  They are subject to latency
introduced by buffering audio and transitioning between kernel and
user space.  On platforms such as the Raspberry Pi, there is often an
I2S interface built into the SoC that provides a very low-latency
connection between the processor and the CODEC.  Since 2005, I have
been creating embedded software that uses these interfaces directly
without an OS such as Linux.  However, there is a great advantage when
creating new devices to use a standard OS such as Linux.  With the
current use of inexpensive multicore SoC chips, we have an
alternative.  We can create a real-time thread that consumes an entire
CPU core similar to how DPDK works in the networking realm.  The code
in this repository will become a library that can be shared and used
by all to create devices with audio latency below 1 millisecond.  The
current state is very rough, but does offer a starting point.
Contributions from other developers will be accepted with appropriate
code review.  Anything contributed must be license compatible with
LGPLv3.