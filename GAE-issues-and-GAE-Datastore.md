


### Issues or modifications made:

We had one issue. If the uploaded image is not present in the datastore it sends the atmospheric image and RGB values and If it's already present in the datastore it only returns RGB values

## Here are the snapshots of all the entities in the GAE dashboard and datastore:

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/datastore.png)
![](https://github.com/Ash1sh7/FacebookExercise/blob/main/datastore1.png)

### data is stored and retrieved using GAE datastore:

Properties: Name/ID-this is the Key that datastore creates to identify each entities. colors - This holds a JSON String that contains the dominant color data we get back from the Google Vision API. The data property in JSON is an array of Object that holds the values of RGB and the score/percentage of that color in the picture. fb_image_id - this is the id for the current photo. image_url - this is a URL of the image source. user_id - this is the facebook id of who owns this photo.

## 3.1 Google App Engine:

Screenshot showing app usage on the google app engine:

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/appengine.png)
![](https://github.com/Ash1sh7/FacebookExercise/blob/main/instances.png)
