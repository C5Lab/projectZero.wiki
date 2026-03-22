# Phishing Portal

## Why do you need this

This feature allows you to quickly set up a new Wifi network by entering its name, for example 'Free Airline Wifi'. When user connects, phishing portal is presented from HTML file asking to log in using for example FB credentials. These are logged into PORTAL.TXT file on sd card and presented on flipper screen.

## How does it work

Operator enters SSID name and selects HTML file. 
When victim connects, operator will see entered credentials on the flipper screen and these will be logged on SD card as well.

## Commands Workflow

1. Pick portal HTML file from SD:
```bash
list_sd
select_html 1
```
2. Start phishing portal with chosen SSID:
```bash
start_portal Free_Airline_Wifi
```
3. Monitor output for client connections and submitted fields:
```text
AP: Client connected - MAC: ...
Password: ...
Portal data saved to portals.txt
```
4. Stop portal:
```bash
stop
```
