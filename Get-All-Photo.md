## Endpoint
/photos

## Method
GET

## Headers
- Authorization : Token Photo

## Response Success
```
{
    "photos": [
        {
            "id": 3,
            "created_at": "2024-02-14T17:39:25.117937+07:00",
            "updated_at": "2024-02-14T17:39:25.117937+07:00",
            "title": "Beautiful Liz",
            "caption": "this photo of Liz",
            "photo_url": "127.0.0.1:8080/fileUpload/c93e7897-f8eb-4d90-9868-0c0a0f416d98.jpg",
            "comments": [],
            "UserID": 3,
            "User": {
                "id": 3,
                "created_at": "2024-02-14T12:21:36.784142+07:00",
                "updated_at": "2024-02-14T12:21:36.784142+07:00",
                "username": "isnandamz98",
                "email": "isndmz@gmail.com",
                "password": "$2a$08$Mk.E6Ozb2fX/YwIcKAuJJu6QYh2NYXf6N1TEU.r7jpBX4a0P/4Ahi",
                "age": 9,
                "photos": null,
                "comments": null,
                "SocialMedias": null
            }
        },
        {
            "id": 6,
            "created_at": "2024-02-14T18:25:21.819643+07:00",
            "updated_at": "2024-02-14T18:25:21.819643+07:00",
            "title": "Beautiful Liz 1",
            "caption": "this photo of Liz 1",
            "photo_url": "127.0.0.1:8080/fileUpload/c050c684-00d1-40ba-8a99-b08f461c8915.jpg",
            "comments": [],
            "UserID": 3,
            "User": {
                "id": 3,
                "created_at": "2024-02-14T12:21:36.784142+07:00",
                "updated_at": "2024-02-14T12:21:36.784142+07:00",
                "username": "isnandamz98",
                "email": "isndmz@gmail.com",
                "password": "$2a$08$Mk.E6Ozb2fX/YwIcKAuJJu6QYh2NYXf6N1TEU.r7jpBX4a0P/4Ahi",
                "age": 9,
                "photos": null,
                "comments": null,
                "SocialMedias": null
            }
        },
        {
            "id": 7,
            "created_at": "2024-02-15T22:41:43.020204+07:00",
            "updated_at": "2024-02-15T22:41:43.020204+07:00",
            "title": "Beautiful Liz 1",
            "caption": "this photo of Liz 1",
            "photo_url": "127.0.0.1:8080/fileUpload/75a43320-ef4d-4700-bf83-5f460ce3bfba.jpg",
            "comments": [],
            "UserID": 3,
            "User": {
                "id": 3,
                "created_at": "2024-02-14T12:21:36.784142+07:00",
                "updated_at": "2024-02-14T12:21:36.784142+07:00",
                "username": "isnandamz98",
                "email": "isndmz@gmail.com",
                "password": "$2a$08$Mk.E6Ozb2fX/YwIcKAuJJu6QYh2NYXf6N1TEU.r7jpBX4a0P/4Ahi",
                "age": 9,
                "photos": null,
                "comments": null,
                "SocialMedias": null
            }
        },
        {
            "id": 9,
            "created_at": "2024-02-16T12:43:04.869074+07:00",
            "updated_at": "2024-02-16T12:43:04.869074+07:00",
            "title": "IVE Liz Beautiful",
            "caption": "Caption IVE Liz Beautiful",
            "photo_url": "127.0.0.1:8080/fileUpload/338645e3-c786-48aa-a6be-809464132dcb.jpg",
            "comments": [
                {
                    "id": 4,
                    "created_at": "2024-02-16T12:50:39.463684+07:00",
                    "updated_at": "2024-02-16T12:50:39.463684+07:00",
                    "message": "test comment 2",
                    "UserID": 3,
                    "User": null,
                    "PhotoID": 9,
                    "Photo": null
                }
            ],
            "UserID": 3,
            "User": {
                "id": 3,
                "created_at": "2024-02-14T12:21:36.784142+07:00",
                "updated_at": "2024-02-14T12:21:36.784142+07:00",
                "username": "isnandamz98",
                "email": "isndmz@gmail.com",
                "password": "$2a$08$Mk.E6Ozb2fX/YwIcKAuJJu6QYh2NYXf6N1TEU.r7jpBX4a0P/4Ahi",
                "age": 9,
                "photos": null,
                "comments": null,
                "SocialMedias": null
            }
        }
    ]
}
```