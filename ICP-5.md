Name: Kartheek Katta

Class id: 25

AIM: To create an android app to display users current location with a marker on the map along with the coordinate details.

Creating new project:
Creating a new project in the android studio , the studio will ask all the requirements that we need to have in the app

![](https://github.com/KARTHEEK333/ASE-Assignments/blob/master/ICP%205/documentation/project.PNG)

We choose the googlemap activity since we are buliding a location finder app

![](https://github.com/KARTHEEK333/ASE-Assignments/blob/master/ICP%205/documentation/gallery.PNG)


GoogleMapAPI Keys:

We can generate the keys using the google developer console and request the api credentials

![](https://github.com/KARTHEEK333/ASE-Assignments/blob/master/ICP%205/documentation/googlemapAPI.png)


Code Snippets:

Here the OnMapReady method is called when the maps are ready and we use the location manager to get location service method
![](https://github.com/KARTHEEK333/ASE-Assignments/blob/master/ICP%205/documentation/code_1.png)

we write code to get the location of the user, here we have used the GPS_PROVIDER to get the lat and lng of the user

![](https://github.com/KARTHEEK333/ASE-Assignments/blob/master/ICP%205/documentation/code_2.png)

Here we copy the GoogleMap api in the strings

![](https://github.com/KARTHEEK333/ASE-Assignments/blob/master/ICP%205/documentation/code_3.png)

Output:

As we can see we get the coordinates of our location with marker on it.

![](https://github.com/KARTHEEK333/ASE-Assignments/blob/master/ICP%205/documentation/Output2.PNG) 

Note:
I am not getting the exact coordinates of my location, I have also done the debugging process but I think it is the emulators fault.
I am also posting my debugging process video link below:
https://youtu.be/pBQ9n_yfVyE
