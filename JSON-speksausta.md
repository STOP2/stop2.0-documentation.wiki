Kyselyt osoitteeseen 'http://stop20.herokuapp.com/stops?lon=x&lat=y' palauttaa seuraavan muotoisen JSON-tiedoston:

    {"stops": [{
		"stop": {                                                      #pysäkin tiedot
			"stop_code": "3597",
			"stop_name": "A.I. Virtasen aukio",
			"schedule": [{                                         #yksittäisen bussin tiedot
				"arrival": 0,                                  #minuutteina
				"destination": "Rautatientori",
				"routeId": "HSL:1055",
				"line": "55",
				"vehicle_id": "UGF0dGVybjpIU0w6MTA1NToxOjAx",
                                "vehicle_type": 3                            
			}, ...lisää busseja]
     },...lisää pysäkkejä}]
    }


vehicle_type:
0 - ratikka,
1 - metro,
3 - bussi,
4 - lautta