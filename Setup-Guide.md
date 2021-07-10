![](https://i.ibb.co/y0tY7zG/IMG-5175-copy.png)


Project Requirements

1x Raspberry pi(Pi zero w is recommended)
1x Push Button, or however many you want
(*Optional) Access to a 3D Printer

Summary:
This project uses a raspberry pi to swap between Virtual Machines on Unraid. The main reason I made this was so that I could swap between my cryptocurrency mining VM and my gaming VM that use the same GPU, This way it is way faster for me to grab my oculus and connect to the computer without having to physically access it.   

We will need 2 Bash scripts and one python script.


The following two scripts will be stored inside an Unraid share, in my case I chose:
/mnt/user/domains/scripts

start_hive.sh
This script will stop the Windows SSD Gaming VM and it will start the hive OS VM

start_windows.sh
This script will stop the hive OS VM and start the Windows SSD Gaming VM

The following python script will be placed inside a raspberry pi:

unraid_control.py
This script will create an SSH session with Unraid and then run either of the scripts depending on it is set up.








