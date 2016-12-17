Welcome to the midi_daemon wiki!   
I want to explain how this project (midi box) works. 
But first you can have a look at how the project looks like:  
https://youtu.be/i2GY16azPKQ  
https://www.youtube.com/watch?v=9GM8CaPYFEA  
https://www.youtube.com/watch?v=D59OYzyZ_ic  
or if you are in China  
http://v.youku.com/v_show/id_XMTg2OTQ2MTM3Mg==.html?spm=a2hzp.8244740.userfeed.5!2~5~5~5!3~5~A
http://v.youku.com/v_show/id_XMTgzNzU4MDY4NA==.html?spm=a2hzp.8244740.userfeed.5!3~5~5~5!2~A  
http://v.youku.com/v_show/id_XMTgzNzU4Mzg5Mg==.html?spm=a2hzp.8244740.userfeed.5!2~5~5~5!2~A  
  
This project's purpose is to build one open platform which can change everything into an instrument and play (also record maybe) wherever you want with very low cost.

Midi box contains two hardware, three SW.  
HW:  
1. MIDI Daemon board: It is one Orange pi with one USB CSR bluetooth dongle. Raspberry pi 3 is also OK.   
2. MIDI Controller board: It consists of one STM32F103 board which is mounted with one HC-05 BT module and one 8 X 8 matrix key board (actually 4 pieces of 4x4 keyboard). The keyboard used one ZLG7289 IC to monitor key press and send MCU INT signal to trigger MCU start to use SPI to read the pressed key. Now I am changing the MCU to CH451 because ZLG7289 sucks.  

SW:  
1. MIDI daemon: Running on MIDI Daemon board. This application will keep waiting and reading message from bluetooth channel. It will also keep waiting and reading message from Unix Domain socket which was used by back end web application to IPC. If any valid data is received, it will use these data to compose MIDInote event and send it to Synthesizer which can be FluidSynth or TiMidity.  
2. MIDI web: Lighttpd + PHP + mysql; CodeIgniter + ion auth; Bootstrap + Jquery. PHP used Unix domain socket to exchange data with MIDI daemon application running on orange pi.  
3. MIDI controller: FW running on STM32 based board. It will keep monitoring keyboard and other input, send data to MIDI daemon via bluetooth if any event happened (like key pressed).   
Data flow:  
![Data flow](http://s.pictub.club/2016/11/18/KpZFn.png)
  
Fruitware  
Any fruit, I used banana because it is the most cheapest fruit I can easily get from downstairs. It is just ADC.  
![Fruit as input](http://s.pictub.club/2016/12/17/sakqjG.jpg)  
  
Overview of MIDI controller (STM32 + keyboard):  
![Overview](http://s.pictub.club/2016/11/18/Kopa1.png)  
MIDI controller used one STM32F103 MCU as controller, one HC-05 bluetooth(BT) module and one keyboard which communicate MCU via SPI. MCU will monitoring keyboard to see if there is any key pressed. If yes, read the pressed key number via SPI and send the key number to MIDI daemon via BT. In future other device can be also used as input, like potentiometer, mic， Vibration Sensor or any other sensors. We can even analyze input voice's frequency and change i to another tone. For now the keyboard is not stable, 0x00 may be red randomly after any key was pressed.    
  
Orange Pi running MIDI daemon and MIDI web:      
![daemon](http://s.pictub.club/2016/11/18/Kp7pW.png)   
The daemon application is quite simple, just receive data from BT or Unix Domain socket and transfer them to Synthesizer's port which was specified as input argument. The Synthesizer can be FluidSynth or TiMidity and the sound font is soundfont-fluid ([soundfont](https://www.archlinux.org/packages/?name=soundfont-fluid)). For now the problem of MIDI daemon is latency.  
  
Web page used to modify some parameter which is not easy to change using MIDI controller. Web application's back end is PHP and Unix socket is used to transmit data to MIDI daemon application.  
![MIDI web](http://s.pictub.club/2016/11/18/KpdS8.png)  

To use MIDI and sequencers, your kernel must be compiled with related compatibility. Just enable all MIDI related items, and also items contain "seq" key word.  
1. Download FluidR3_GM.SF2 from the address above (you may need unpack) and place it in your file system.  
2. Install jackd2 by apt-get. But two things are still needed to be done to successfully run jackd:  
    a. Add below lines in /etc/profile:  
        DBUS_SESSION_BUS_ADDRESS=unix:path=/run/dbus/system_bus_socket   
        export DBUS_SESSION_BUS_ADDRESS
    b. Add permission in /etc/dbus-1/system.conf: (Audio2 is the USB DAC, if you are using other sound card, change the number)   
        \<policy user="pi">  
            \<allow own="org.freedesktop.ReserveDevice1.Audio2"/>  
        \</policy>   
3. Install fluidsynth by apt-get  
4. You need to run the Bluetooth daemon in 'compatibility' mode. Edit /etc/systemd/system/dbus-org.bluez.service and add '-C' after 'bluetoothd'. (You need to install bluez first.)   
5. Add the below command in your startup script.  
\# For seq   
su -l pi -c "jackd -d alsa --device hw:2 --rate 44100 --period 128 &"  \# need to use pi to run this command because during installation pi was used in the configuration  
su -l pi -c "fluidsynth --audio-driver=jack --connect-jack-outputs -is /usr/share/soundfonts/FluidR3_GM.SF2 &"    
  
\# For bluetooth  
sudo sdptool add SP  
sudo python3 /home/pi/blueagent5.py -p 1234 &  
  
(Last one is the script used to accept bluetooth's pairing. You need python to execute it. https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=87138&p=752712#p752712)   
Reboot.   
