```javascript
{
    "entities": {
        "users": {
            1: {
                "id": 1,
                "username": "john",
                "email": "john@mail.com",  
            },
            2: {
                "id": 2,
                "username": "bob",
                "email": "bob@mail.com",  
            }
          },
          "listings": {
            1: {
                "id": 1,
                "ownerId": 1,
                "status": "active",
                "dealType": "for sale",
                "description": "Great starter home in the Bayview neighboor with 3 beds and 1 bath on upper level - updated kitchen and bathroom, lower level consist one large family room and second bath.",
                "zip": "94124",
                "state": "CA",
                "city": "San Francisco",
                "address": "1826 Keith St",
                "latitude": 40.7837397,
                "longitude": -122.3980682,
                "bedroom": 3,
                "bathroom": 1, 
                "size": 1101,
                "yearBuilt": 1955,
                "price": 1999999,
                "listingType": "house"
            },
            2: {
                "id": 2,
                "ownerId": 2,
                "status": "active",
                "dealType": "for sale",
                "description": "An authentic Mid-Century Modern, the Kellogg House is a standout on Potrero Hill. Built in 1948 by F.J. McCarthy, the home was extensively expanded in 2015 on a double-lot near the top of the coveted North Slope with panoramic views of the City skyline.",
                "zip": 94107,
                "state": "CA",
                "city": "San Francisco",
                "address": "1740 20th St",
                "latitude": 45.7837397,
                "longitude": -130.3980682,
                "bedroom": 3,
                "bathroom": 3,
                "size": 2976,
                "yearBuilt": 1950,
                "price": 8700000,
                "listingType": "house"
            },
        },
        "favorites":{
            1: {
                "id": 1,
                "ownerId": 1,
                "listingsId": 2
            },
            2: {
                "id": 2,
                "ownerId": 2,
                "listingsId": 1
            }
        },
        "ui": {
            "modal": "true/false",
            "loading": "true/false"
        },
        "errors": {
            "login": ["Incorrect username/email/password combination"],
            "listingForm": ["Field cannot ba blank"]
        },
        "session": {
            "currentUserId": 1
        }
    }
}
```