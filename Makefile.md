mosquitto clientti ja subscribe

`sudo apt-get install mosquitto-clients`

`mosquitto_sub -t ""stoprequests/1234" -h "epsilon.fixme.fi"`

pyyntö

`curl --data "" http://localhost:5000/stoprequests`

data esim. 

`{"bus_id": "1234", "stop_id": "HSL:1282106", "request_type": "stop"}`