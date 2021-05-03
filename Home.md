# Proposal for (CS-651) Project1

## Topic: PhotoAlbum_By_Categorization_UsingGCV

This social networking application is based upon Facebook and Google Computer Vision. The purpose is to fetch photos of the user from their Facebook account and analyze the user photo category using Google SaaS computer vision APIs. These APIs would create different labels of images and store them in Google DataStore along with URLs of respective images. Based upon these labels the app would compare the relative information such as the background of the image or the scenario of the image and create an album of the user describing the places they have been to. We will include a search option that will show images based upon Label search.

Database - Google DataStore

Image Source - Facebook user's account

Computer Vision - Google SaaS Computer Vision

FB Application feature - Image sorting and viewing in different categories

### Application Workflow:

1. Login to the Facebook user account and retrieve user photos for specific date range.
2. Retrieved photos will be initially searched into Google Datastore. If not available it’ll be sent to Google Cloud Vision API whose results will be stored in the Google Datastore.
3. Analyze and categorize user's images using Google Vision API, based upon which we would create album with different categories like landscape, popular places, etc.
4. Depending upon the image properties, we will create album.
5. The result page displays the photo album depending on different categories.

### Implementation:

**We will categorize photos into following categories by using response from google vision API:**

**Place:** We will categorize landmarks and normal images with just places in it. To categorize into landmark we will be using the information given in "landmarkAnnotations" array of the response of the google vision API which comes only when any landmark is present in the image.
![landmark](https://github.com/shivanipathak/PhotoAlbum_By_Categorization_UsingGCV/blob/main/images/Landmark.png)
 

**Thing:** This folder will include images of objects like a table or ball etc. This information is available is "localizedObjectAnnotations" array of the google vision API response.
![table](https://github.com/shivanipathak/PhotoAlbum_By_Categorization_UsingGCV/blob/main/images/thing.png)
 

**Animals:** This folder will have images of only Animals . We will have predefined data set of name of animals that can be identified by our application. We will be using "objects" and "labels" for this categorization. 
![animal](https://github.com/shivanipathak/PhotoAlbum_By_Categorization_UsingGCV/blob/main/images/animal.png)

**Landscape:** This folder will include images of nature and landscape e.g mountains, valley, beach with no person present in the image. We will be using information in "labelAnnotations" of the google vision API response. 
![landscape](https://github.com/shivanipathak/PhotoAlbum_By_Categorization_UsingGCV/blob/main/images/nature.png)

**People:** If image has a person with different things or even with popular places. We will categorize those images into person folder. In this category we will also categorize images on the basis of number of people present in the image. If there are more than 3 people then it'll be moved to grouped people folder. Images with less than or equal to 3 people will be in separate folder. To achieve this we will be using "Person" and "faces" information provided by google vision API. By counting number of person in response we will be categorizing images. 
![people](https://github.com/shivanipathak/PhotoAlbum_By_Categorization_UsingGCV/blob/main/images/people.png)

**We will be setting a priority to decide on the category:**
If response has "landmarkAnnotations" then image will definitely go to the landmarks folder.
If It has faces and person in the response then it'll be categorized to People folder.
If response do not have landmarks , faces , person field in Objects then it'll be categorized into landscape. 
 


### UI Mock-Up Screen

> LOGIN Page

![Login page](https://github.com/shivanipathak/PhotoAlbum_By_Categorization_UsingGCV/blob/main/images/WhatsApp%20Image%202021-03-30%20at%208.22.09%20PM.jpeg)

> Album
![Album](https://github.com/shivanipathak/PhotoAlbum_By_Categorization_UsingGCV/blob/main/images/Screen%20Shot%202021-04-13%20at%2012.04.30%20AM.png)

 