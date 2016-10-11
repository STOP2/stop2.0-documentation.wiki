## STOP2.0 REST API

     ../stops/

     GET: /stops?lat=60.203978&lon=24.9633573

     ../stoprequests

     POST: /stoprequests

     ( GET: /stoprequests/{vehicle_id} )
  
     ( POST: /stoprequests/report )

POST-pyyntö osoitteeseen "/stoprequests/report" Ottaa vastaan seuraavan muotoista JSON:ia:

    {
	    trip_id: -,
	    stop_id: -,
	    timestamp: -
     }

## Kyselyt osoitteeseen 'http://stop20.herokuapp.com/stops?lon=x&lat=y' palauttaa seuraavan muotoisen JSON-tiedoston:



    {"stops": [{
		"stop": {                                                      #pysäkin tiedot
			"stop_id": "HSL:123454345",
                        "stop_code": "3597",
			"stop_name": "A.I. Virtasen aukio",
			"schedule": [{                                         #yksittäisen bussin tiedot
				"arrival": 0,                                  #minuutteina
				"destination": "Rautatientori",
				"routeId": "HSL:1055",
				"line": "55",
				"vehicle_id": "UGF0dGVybjpIU0w6MTA1NToxOjAx",
                                "vehicle_type": 3,  
                                "trip_id": "34354366547564543"                          
			}, ...lisää busseja]
     },...lisää pysäkkejä}]
    }

vehicle_type:
0 - ratikka,
1 - metro,
3 - bussi,
4 - lautta

## Backendin viesti kuljettajapäättelle (MQTT):

     {"stop_id": "1234", "request_type": "stop/cancel"}

## Käyttäjän pysähtymispyyntö backendille (http-post):

    {"trip_id": "12346754334", "stop_id": "HSL:1282106", "request_type": "stop/cancel"}
  
  
