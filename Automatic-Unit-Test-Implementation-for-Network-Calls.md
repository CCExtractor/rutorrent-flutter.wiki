# 🛠️ Automatic Unit/Widget Testing

The implementation as well as the file structure for the tests will be similar to the guidelines of the stacked architecture. For more info on [testing guidelines click here](/CCExtractor/rutorrent-flutter/wiki/Testing).

![324444444](https://user-images.githubusercontent.com/47276307/188279565-808dca3f-eb1c-42c5-b5d8-7af93f68053b.png)

To stub network calls we will create an extension class to the ```MockIOClient``` in the ```mock_ioclient.data``` file and override the ```post()``` and ```get()``` calls of this class. This will enable us to return the required test data response since we are not making actual network calls. 

Once we override these functions we can use a simple switch statement to return the correct data depending upon the call arguments. 

# Steps for adding a test that requires a network call to be stubbed

1. Add the hardcoded data of the body that is sent (incase of a POST call) and the response from API in the ```test_data.dart``` file.
2. In the ```mock_ioclient.dart``` file, make sure the POST/GET call from the function returns the data from Step 1 using appropriate checks.
3. Add the test in the ```api_service_test.dart``` file

