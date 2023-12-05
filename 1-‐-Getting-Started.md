It is recommended that you set up your own server as indicated in the Backend section. This will lead to you have a different IP address than us so you will have to replace instances of OUR_SERVER_IP with your own server Ip

# 3rd-party tools, libraries, SDKs, APIs 

## Frontend
There is nothing additional required to install on the frontend as ARKit and MapKit (linked below) are included with Xcode. Note that ARKit and MapKit are used instead of RealityKit despite them being the older libraries since RealityKit is not distributed with XCode 15. Additionally, you will find, like us, that setting up your frontend with ARKit and MapKit is far more intuitive.

- [Apple ARKit](https://developer.apple.com/documentation/arkit)
- [Apple MapKit](https://developer.apple.com/documentation/mapkit/)


## Backend

Follow the ['Chatter Lab'](https://eecs441.eecs.umich.edu/asns/chatter) in order to set up an AWS server for your backend server.
The rest of the backend setup follows from the ['Signin Lab'](https://eecs441.eecs.umich.edu/asns/signin), ['Images Lab'](https://eecs441.eecs.umich.edu/asns/images), and ['Maps Lab'](https://eecs441.eecs.umich.edu/asns/maps). The only two exceptions are these two libraries that you must install as follows:   

* [`shortuuid`](https://pypi.org/project/shortuuid/)
* [`simplejson`](https://pypi.org/project/simplejson/)

As used in the labs, included for your convenience below are links to key resources:
- [PostgreSQL](https://www.postgresql.org/)
- [Django](https://www.djangoproject.com/)
- [Gunicorn](https://gunicorn.org/) 
- [Nginx](https://nginx.org/en/)

## Self Signed Certificate

Our self signed certificate is available for your use. It is titled `selfsigned.crt` and can be found in the root directory of the GitHub repo. 
