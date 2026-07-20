# What is OS?
- System software that acts as bridge b/w user and computer hardware.
- Manages hardware resources and provides an environment where application programs can run.
- First software loaded when the computer starts.
- Allows user to interact with the computer through a user-friendly interface.
- Linux, Gentoo, BSD based OS's, Windows, Android, iOS.

# Tasks of OS:
 1) memory management
 2) file management
 3) device management
 4) processor management
 5) security
 6) error detection
 7) coordination between software and hardware
 8) job accounting

`[user] -> [software layer [[system software], [Application Software]] -> [Operating System]] -> [hardware Layer [Cpu], [Ram], [i/o]`

# OS Layer Architecture
- layers:
  - layer 0: kernel layer
  - layer 1: device drivers
  - layer 2: process & memory management
  - layer 3: file system layer
  - layer 4: system applications (OS)
  - layer 5: user applications (user space)

# types of operating systems 
1) Batch OS *
2) Multi-programming OS (one physical processor) (one after another but executes another in case of i/o)   *
3) Multi-tasking OS  / time sharing (one physical processor) ('P1 -1ms-> P2 -1ms-> P1')                    *
4) Multi-processing OS (current type of OS) (utilize multiple processors) (+multitasking)                  *
  - symmetric (same processing speed of all *cores)
  - asymmetric
5) Real time OS
  - Hard Real-Time : immediate action
  - Soft Real-Time : some delay is acceptable
6) Distributed OS : multiple independent computers connected through a network (appear a single system)

# System Services and System Calls
- 
