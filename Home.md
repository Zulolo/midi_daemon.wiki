Welcome to the midi_daemon wiki!   
I want to explain how this project (midi box) works.  
Midi box contains two hardware, three SW.  
HW:  
1. MIDI Daemon board: It is one Orange pi with one USB CSR bluetooth dongle. Raspberry pi 3 is also OK.   
2. MIDI Controller board: It consists of one STM32F103 board which is mounted with one HC-05 BT module and one 8 X 8 matrix key board (actually 4 4x4 keyboard)
SW:  
1. MIDI daemon: Running on MIDI Daemon board. This application will keep waiting and reading message from bluetooth channel. It will also keep waiting and reading message from Unix Domain socket which was used by back end web application to IPC. If any valid data is received, it will use these data to compose MIDInote event and send it to Synthesizer which can be FluidSynth or TiMidity.  
2. MIDI web: Lighttpd + PHP + mysql; CodeIgniter + ion auth; Bootstrap + Jquery. PHP used Unix domain socket to exchange data with MIDI daemon application running on orange pi.  
3. MIDI controller: FW running on STM32 based board. It will keep monitoring keyboard and other input, send data to MIDI daemon via bluetooth if any event happened (like key pressed).   
Data flow:  
![Data flow](http://s.pictub.club/2016/11/18/KpZFn.png)
  
Overview of MIDI controller (STM32 + keyboard):  
![Overview](http://s.pictub.club/2016/11/18/Kopa1.png)  
  
Orange Pi running MIDI daemon and MIDI web:      
![daemon](http://s.pictub.club/2016/11/18/Kp7pW.png)   
  
Web page used to modify some parameter which is not easy to change using MIDI controller:  
![MIDI web](http://s.pictub.club/2016/11/18/KpdS8.png)  

sudo fluidsynth -a alsa -m alsa_seq -r 48000 -is /usr/share/soundfonts/FluidR3_GM.SF2 &    
sudo sdptool add SP   
sudo python3 /home/pi/blueagent5.py -p 1234 &  (https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=87138&p=752712#p752712)   
You need to run the Bluetooth daemon in 'compatibility' mode. Edit /etc/systemd/system/dbus-org.bluez.service and add '-C' after 'bluetoothd'. Reboot.   
