Welcome to the midi_daemon wiki!  
I want to explain how this project (midi box) works.  

sudo fluidsynth -a alsa -m alsa_seq -r 48000 -is /usr/share/soundfonts/FluidR3_GM.SF2 &  
sudo sdptool add SP  
sudo python3 /home/pi/blueagent5.py -p 1234 &  (https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=87138&p=752712#p752712)  
You need to run the Bluetooth daemon in 'compatibility' mode. Edit /etc/systemd/system/dbus-org.bluez.service and add '-C' after 'bluetoothd'. Reboot.
