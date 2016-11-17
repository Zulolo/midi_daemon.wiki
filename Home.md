Welcome to the midi_daemon wiki!   
I want to explain how this project (midi box) works.  
Midi box contains two hardware, two SW and one FW.  
HW 1: One raspberry pi 3 or Orange pi (with one USB CSR BT dongle) board with bluetooth.  -- Midi daemon & midi web SW  
HW 2: One STM32F103 board which is mounted with one HC-05 BT module and one 8 X 8 matrix key board (actually 4 4x4 keyboard). -- Midi controller FW  
  
Overview of controller (STM32 + keyboard):  
![Overview](http://s.pictub.club/2016/11/18/Kopa1.png)  
  
Orange Pi running MIDI daemon and MIDI web:      
![daemon](http://s.pictub.club/2016/11/18/Kp7pW.png)   

sudo fluidsynth -a alsa -m alsa_seq -r 48000 -is /usr/share/soundfonts/FluidR3_GM.SF2 &    
sudo sdptool add SP   
sudo python3 /home/pi/blueagent5.py -p 1234 &  (https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=87138&p=752712#p752712)   
You need to run the Bluetooth daemon in 'compatibility' mode. Edit /etc/systemd/system/dbus-org.bluez.service and add '-C' after 'bluetoothd'. Reboot.   
