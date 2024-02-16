## Endpoint
/photos

## Method
POST

## Headers
- Authorization : Token User

## Form
**Required**
- title
- caption
- photo [file]

## Example Request
**Body Content Type** : multipart/form-data
```
{
    "title" : "title photo",
    "caption" : "caption photo",
    "photo" : [file]
}
```

## Response Success
```
{
    "id": 10,
    "created_at": "2024-02-16T14:54:48.7550638+07:00",
    "updated_at": "2024-02-16T14:54:48.7550638+07:00",
    "title": "IVE Liz Beautiful 1",
    "caption": "Caption IVE Liz Beautiful 1",
    "photo_url": "127.0.0.1:8080/fileUpload/6d1d5256-d393-4377-8b8e-c619db855c3d.jpg",
    "comments": null,
    "UserID": 3,
    "User": {
        "id": 3,
        "username": "isnandamz98",
        "email": "isndmz@gmail.com",
        "password": "",
        "age": 9,
        "photos": null,
        "comments": null,
        "SocialMedias": null
    }
}
```