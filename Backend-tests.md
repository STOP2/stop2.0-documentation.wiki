###Unit tests:

- test_services.py: Testing functions in DigitransitAPIService class in file services.py. Tests use a mocked API (…/tests/mock-hsl-api/) from [original hsl digitransit API](https://digitransit.fi/en/developers/). Mock-hsl-api is a tailored version of original hsl-api for testing purposes and it can be extended by adding new data to the api.py file when needed. Additionally there is a file ’…/src/tests/mock/mock_push_service.py’ to mock the use of push notification service.   

- test_stop.py: Testing functions of controller file stop.py. The test depending on real life traffic data (test_unicode_destination_name()) is forced to operate with fixed time by freeze_time from FreezeGun library. This prevents empty query results (i.e. test failure) at nighttime.

- solving potential issues:
   - Using time fixing ability of FreezeGun library solves the instability of testing time sensitive functionalities. In the future it may be beneficial to use fixed time also in the test_services.py as it enables the simplification of data in mock-hsl-api to a certain time range.

   - Running mock-hsl-api in a docker container when running tests locally can lead to test errors at midnight (from 12 a.m. to 1.59 a.m.). This seems to happen due to the confusion of timezones. A docker container’s time is at UTC time, not at local timezone’s time. This can be solved either by running mock-hsl-api locally without docker or adding “-v /etc/localtime:/etc/localtime:ro” and “-v /etc/timezone:/etc/timezone:ro” to ‘docker run’ command.

   - More discussion on these issues: https://github.com/STOP2/stop2.0-backend/issues/47.


###Integration tests:

- integration_test.sh: Shell script testing the results of the requests made to back end’s API running on the local server. These are the same requests the application’s front end will make to the back end. Improvements needed to make these tests more nontrivial.

- known issues:
    - Running time sensitive tests relying on real API data will fail at times when there is no ongoing traffic. There is no mock for integration tests at the moment. Thus, there is no integration tests with dependencies on the certain time of the day.

###Manual testing: 
- Additionally, lot of manual testing, both unit and integration, has been done to ensure the application’s back end is working as expected.