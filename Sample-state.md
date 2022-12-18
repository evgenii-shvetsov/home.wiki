```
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
                "owner_id": 1,
                "status":,
                "deal_type":,
                "description":,
                "zip":,
                "state":,
                "city":,
                "address":,
                "bedroom":,
                "bathroom":,
                "size":,
                "year_built":
            },
            2: {
                "id": 2,
                "owner_id": 2,
                "status":,
                "deal_type":,
                "description":,
                "zip":,
                "state":,
                "city":,
                "address":,
                "bedroom":,
                "bathroom":,
                "size":,
                "year_built":
            },
        },
        "favorites":{
            1: {
                "id": 1,
                "owner_id": 1,
                "listings_id": 2
            },
            2: {
                "id": 2,
                "owner_id": 2,
                "listings_id": 1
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