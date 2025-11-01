# Why do you need this

This feature allows you to quickly set up a new Wifi network by entering its name, for example 'Free Airline Wifi'. When user connects, phishing portal is presented from HTML file asking to log in using for example FB credentials. These are logged into PORTAL.TXT file on sd card and presented on flipper screen.

# How does it work 

Operator enters SSID name and selects HTML file. 
When victim connects, operator will see entered credentials on the flipper screen and these will be logged on SD card as well.

# CLI workflow

list_sd

select_html <number>

start_portal <SSID>