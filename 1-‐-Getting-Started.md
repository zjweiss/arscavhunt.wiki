It is recommended that you set up your own server as indicated in the ['Backend'](https://github.com/zjweiss/arscavhunt/wiki/1-%E2%80%90-Getting-Started#backend) section. Doing this means that your server will be hosted on a different IP address so you will have to replace instances of 3.142.74.134 (our server IP) with your own server IP across our frontend files.

# 3rd-party tools, libraries, SDKs, APIs 

## Frontend
There is nothing additional required to install on the frontend as ARKit and MapKit (linked below) are included with Xcode. Note that ARKit and MapKit are used instead of RealityKit despite them being the older libraries since RealityKit is not distributed with XCode 15, unless you have a developer's license. Additionally, you will find, like us, that setting up your frontend with ARKit and MapKit is far more intuitive.

- [Apple ARKit](https://developer.apple.com/documentation/arkit)
- [Apple MapKit](https://developer.apple.com/documentation/mapkit/)


## Backend

Follow the ['Chatter Lab'](https://eecs441.eecs.umich.edu/asns/chatter) in order to set up an AWS server for your backend server. You can also refer to the same lab to set up PostgresSQL, Django, Gunicorn and Ngnix (links are available below for your reference). The rest of the backend setup follows from the ['Signin Lab'](https://eecs441.eecs.umich.edu/asns/signin), ['Images Lab'](https://eecs441.eecs.umich.edu/asns/images), and ['Maps Lab'](https://eecs441.eecs.umich.edu/asns/maps). The only two exceptions are these two libraries that you must install as follows:   

* [`shortuuid`](https://pypi.org/project/shortuuid/)
* [`simplejson`](https://pypi.org/project/simplejson/)

As used in the labs, included for your convenience below are links to key resources:
- [PostgreSQL](https://www.postgresql.org/)
- [Django](https://www.djangoproject.com/)
- [Gunicorn](https://gunicorn.org/) 
- [Nginx](https://nginx.org/en/)

## Database

Once you have the server and Postgres set up, you can find the scripts to initialize the database at the file path `db/seed.sql`.

## Self Signed Certificate

Our self signed certificate is available for your use. It is titled `selfsigned.crt` and can be found in the root directory of the GitHub repo. However, this will not be of much use as you will have your own server IP and thus will need to make a new one according to the instructions detailed in the ['Chatter Lab'](https://eecs441.eecs.umich.edu/asns/chatter). Then you can replace our self signed certificate with yours and use as appropriate.
