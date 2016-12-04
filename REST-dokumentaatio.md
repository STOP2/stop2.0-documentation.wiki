## STOP2.0 REST API

     ../stops

     GET: /stops?lat=60.203978&lon=24.9633573 (&rad=500)

     GET: /stops/beacons?major=1234&minor=1234

     ../stoprequests

     POST: /stoprequests

     GET: /stoprequests?request_id:123

     POST: /stoprequests/cancel?request_id

     POST: /stoprequests/report

     ../routes

     GET: /routes?trip_id=HSL:3001K_20161003_Ma_1_1156 (&stop_id=HSL:123910923)

    ../buses
    POST: /buses/beacons

send:

    {"busbeacons": [
                    {"major": 1234, 
                    "minor": 4321}
                 ]
    }

return:

    {"buses": [
               {"major": 1234,
                "minor": 6342,
                "number": 54,
                "trip_id": 593745987439}
              ]
    }

## Kyselyt osoitteeseen 'http://stop20.herokuapp.com/stops?lon=x&lat=y' palauttaa seuraavan muotoisen JSON-tiedoston:



    {"stops": [{
		"stop": {                                                      #pysäkin tiedot
			"stop_id": "HSL:123454345",
                        "stop_code": "3597",
			"stop_name": "A.I. Virtasen aukio",
                        "distance": 79
			"schedule": [{                                         #yksittäisen bussin tiedot
				"arrival": 0,                                  #minuutteina
				"destination": "Rautatientori",
				"route_id": "HSL:1055",
				"line": "55",
                                "vehicle_type": 3,  
                                "trip_id": "34354366547564543",
                                "supportsStopRequests": False
			}, ...lisää busseja]
     },...lisää pysäkkejä}]
    }

vehicle_type:
0 - ratikka,
1 - metro,
3 - bussi,
4 - lautta

## Backendin viesti kuljettajapäättelle (MQTT):

     {
          "stop_ids": [
               {
                    "id": "HSL:1282106",
                    "passengers": 1
               }
          ]
     }

## Käyttäjän pysähtymispyyntö backendille (http-post):

    {
       "trip_id": "HSL:12346754334",
       "stop_id": "HSL:1282106",
       "device_id": "123123",
       "push_notification": false # Halutaanko push notification, vapaaehtoinen, oletuksena true
    }

    Vastaus:

    {"request_id": 1234567}

## Kuljettajan raportointipyyntö backendille (http-post):

    {"trip_id": "12346754334", "stop_id": "HSL:1282106"}
  
  