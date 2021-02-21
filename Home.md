## Welcome to the magtag_aqi wiki!

Project utilizes Adafruit Mag tag:  https://learn.adafruit.com/adafruit-magtag

It is a very utilitarian program to fetch and display air quality information from the EPA Air Now site and display it.  We have a million ways to see the weather around the house.  Current air quality is always a number of taps away.  Last summer, the air quality in my area was terrible and we were constantly checking the current air quality index before doing anything outside.  It would have been nice to have a handy display.  

The data comes from the EPA airnow.gov.  The API is published at https://docs.airnowapi.org/

You can sign up for a free account, get the API key and also test the json output for your area.  

In the near future, I want to add display of the forecast for coming days.  

### Secrets.py
This project uses secrets.py.  Be sure to set your own ssid, wifi password, zipcode, and put your airnow API key in.  