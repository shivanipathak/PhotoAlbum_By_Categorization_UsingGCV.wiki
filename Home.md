# Proposal for (CS-651) Project1

## Topic: PhotoAlbum_By_Categorization_UsingGCV

This social networking application is based upon Facebook and Google Computer Vision. The purpose is to fetch photos of the user from their Facebook account based upon a certain date range and analyze the user photo category using Google SaaS computer vision APIs. These APIs would create different labels of images and store them in Google DataStore along with URLs of respective images. Based upon these labels the app would compare the relative information such as background of the image or the scenario of the image and create an album of the user describing the places they have been to in that period of time.

Database - Google DataStore

Image Source - Facebook user's account

Computer Vision - Google SaaS Computer Vision

FB Application feature - Image sorting and viewing in different categories

Additional FB Services - Sharing on other Social media platform like Twitter, Instagram

### Application Workflow:

1. Login to the Facebook user account and retrieve user photos for specific date range.
2. Retrieved photos should be present in google Datastore. Otherwise, it’ll sent to Google Cloud Vision API whose results will be stored in the Google Datastore.
3. Analyze and recognize the background of the user's images using Google Vision API which would suggests where the places the user has visited.
4. Depending upon the image properties, we will create album of specific time period.
5. The result page displays the photo album depending on different categories depending on window of start and end date.

### UI Mock-Up Screen

> LOGIN Page

![Login page](https://github.com/shivanipathak/PhotoAlbum_By_Categorization_UsingGCV/blob/main/images/WhatsApp%20Image%202021-03-30%20at%208.22.09%20PM.jpeg)

> Album

![Album ](https://github.com/shivanipathak/PhotoAlbum_By_Categorization_UsingGCV/blob/main/images/Screen%20Shot%202021-03-30%20at%208.53.30%20PM.png)

 