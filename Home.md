#AdminKaMU-REST wiki
This repository contains a RESTful API used for communication between the portal and KaMU meters.
This project was done using JavaEE 6 and JAX-RS framework.


##Sequence Diagram
[[https://github.com/IoTitude/AdminKaMU-REST/wiki/images/AdminKamuREST.png]]

##Services
The API is used to change the functionality of the KaMU meters, a finished product should be able to change the meters profile, update the meters version or restart the meter. however, currently only changing the profile is implemented, the rest of the methods only offer testing functionality for the portal.

The context root is as follows: http://localhost:8080/adminkamu

###Changing the profile (POST)
```
http://localhost:8080/adminkamu/webresources/controller/changeProfile
```

Change what a single KaMU meter will be meassuring

###Changing the profile (POST)
```
http://localhost:8080/adminkamu/webresources/controller/sendProfileAll
```

Change what all KaMU meters will be meassuring

###Updating the device (POST)
```
http://localhost:8080/adminkamu/webresources/controller/updateDevice
```

Update a KaMU meters version

###Restart the device (POST)
```
http://localhost:8080/adminkamu/webresources/controller/restartDevice
```

Restart the KaMU meter