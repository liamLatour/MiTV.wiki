The backend is build on python [flask](https://flask.palletsprojects.com/en/2.2.x/) and it's entry point is `api_server.py`.

The backend rest api routes are:
- POST _/upload_ used to upload media
- POST _/upload\_ref_ used to upload a reference image (for facial detection)
- POST _/update/<path:dirname>_ used to modify a directory's name or description
- POST _/login_ used to register an admin user (this is temporary and will be replaced by a more robust authentification)
- POST _/disconnect_ used to disconect an admin user
- GET _/get\_by\_uuid/<uuid>_ used for facial detection, a user is described by it's uuid
- GET _/media\_low\_res/<path:filename> used to fetch low res images
- GET _/media/<path:filename>_ used to fetch medium res images
- GET _/download/<path:filename>_ used to fetch original images
- GET _/vmedia/<path:filename>_ used to fetch video thumbnails
- GET _/vdownload/<path:filename>_ used to fetch original videos
- GET _/architecture/<path:dirname>_ used to get a directory, this is the most used route