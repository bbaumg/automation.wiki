Integration with Google Calendar...
* https://developers.google.com/api-client-library/python/
* https://github.com/google/google-api-python-client/blob/master/samples/README.md
* https://github.com/google/google-api-python-client/tree/master/samples/calendar_api
* https://console.developers.google.com/apis/api
* https://developers.google.com/resources/api-libraries/documentation/calendar/v3/python/latest/index.html

The steps as I can remember them:
```
mkdir gcal2
cd gcal2
sudo pip install virtualenv
virtualenv ENV
source ENV/bin/activate
pip install google-api-python-client
# -- created files from the example
# -- copied json export from developer console OAuth2.0 creds
python calendar_sample.py
# This will error, follow the steps for off browser execution
```

Then use the developer guide to get the calendar data needed.