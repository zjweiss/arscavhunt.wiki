# 3rd-party tools, libraries, SDKs, APIs 


**NOTES FROM ZACH... THERE IS NOTHING SPECIAL THAT YOU NEED TO INSTALL ON THE FRONTEND.... ARKIT AND MAPKIT COME INSTALLED WITH XCODE**
**ARKIT IS THE OLDER AR LIBRARY CREATED BY APPLE, BUT WE CHOSE TO GO WITH THIS LIBRARY RATHER THAN THE NEWER REALITY KIT LIBRARY, AS IT WAS EASIER TO GET SET UP AND REALITY KIT IS NOT BEING DISTRIBUTED WITH XCODE 15**


**Backend**


ADD NOTE ABOUT SELF SIGNED CERT


## Frontend
There is nothing additional required to install on the frontend as ARKit and MapKit (linked below) are included with Xcode. Note that ARKit and MapKit are used instead of RealityKit despite it being the older library since RealityKit is not distributed with Xcode 15. Additionally, you will find, like us, that setting up your frontend with ARKit and MapKit is far more intuitive.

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
