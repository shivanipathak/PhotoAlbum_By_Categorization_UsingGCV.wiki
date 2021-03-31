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
2. Retrieved photos will be 
We will then store Then it verifies if uploaded picture is stored in google Datastore or not. If it’s not present then it’ll send it to Google Cloud Vision API.
 and store to Google data storage.
3. Detect and recognize the places, objects, animals using Google Vision Api suggests where the user has been orthe userhas visited
Analyze the stored photo and return the labels.
Compare the photos which have similar labels
Provide a score for each photo.
Provide a list of categories for the posted photos together with the score.
Present the analysis result to the user.
1. From the Facebook app, the user can retrieve photos.
2. The retrieved photos without any URL will be directly stored in Google Datastore.
3. And the remaining photos will be sent to Google SaaS Computer Vision API and the resultant output will be stored in a data structure hash.
4. The hash will also be stored in Google Datastore.
5. The result page displays the photo album depending on different categories depending on window of start and end date.


Database - Google DataStore

Image Source - Facebook user's account

Computer Vision - Google SaaS Computer Vision

FB Application feature - Sorting images to filter out images with crowd

 