# Installion 

## Hardware Requirements
* Windows OS
* [Joystick](joystick)

## Copy Repo to path
1) [Download repo zip](https://github.com/laureate-institute-for-brain-research/Driving-Task/archive/master.zip)
2) Move the **Driving-Task-master** folder to `C:\`

# *INSTALL INSTRUCTIONS*
1) Install [PsychoPy3](https://www.psychopy.org/download.html)

2) Install ASIO4ALL
	Right now, this is necessary to decrease sound latency.  You may not need to take this step depending on your sound card/drivers.
	ASIO4ALL_2_11_English.exe
	Test latency by running sound_test.py.
		An 'X' will appear and disappear a few times--there should also be a burst of white noise that occurs simultaneously if things are working properly.  If things are not, there may be a delay of ~400ms.
3) Connect [joystick](joystick)


		
## To run the driving task, 
either run StimTool-shortcut or open PsychoPy coder view, then open the StimTool.py script and run it.

You can also go to the [Running Task](running-task) Page to get more info.

**To change the number of trials, edit `Driving\DR_R1.schedule`**