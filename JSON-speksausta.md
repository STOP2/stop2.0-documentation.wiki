Kyselyt osoitteeseen 'http://stop20.herokuapp.com/stops?lon=x&lat=y' palauttaa seuraavan muotoisen JSON-tiedoston:

    {"stops": [{
		"stop": {                                                      #pysäkin tiedot
			"stop_code": "3597",
			"stop_name": "A.I. Virtasen aukio",
			"schedule": [{                                         #yksittäisen bussin tiedot
				"direction": 1,
				"arrival": 0,
				"destination": "Rautatientori - Koskela",
				"routeId": "HSL:1055",
				"line": "55",
				"bus_id": "UGF0dGVybjpIU0w6MTA1NToxOjAx"
			}, ...lisää busseja]
     },...lisää pysäkkejä}]
    }