
# 1. DESCRIPTION

 ## Link 

[https://detectingcolors.appspot.com/](https://detectingcolors.appspot.com/)

 ## 1.1 Code Repository

[Code Repository](https://github.com/Ash1sh7/FacebookExercise/tree/main/Project1)

 ## 1.2 Project Proposal

[Project Proposal](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/Project%201%20Proposal.pdf)

 ## 1.3 Mock up Interface

[Mock Up Interface](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/Mock_up_interface.png)

## 1.4 Java Classes

1.4.1 DetectProperties.Java - This class performs the following task: 1) Invokes Cloud vision API and fetch the Dominant Colors for the images retrieved from Facebook. 2) Store and retrieve image_ID, image_URL, and the labels to/from the Datastore.

1.4.2 HelloAppEngine.Java - This class performs the following task: 1) Invokes Cloud vision API and fetch the labels for the images uploaded to blobstore from Desktop. 2) Store and retrieve image_ID, image_URL, and the labels to/from the Datastore.

## 1.5 JSP Files

1.5.1 Index.JSP -

1.  Provides an interface to select images either from Facebook or upload from the local file system.
1.  If the user selects an image from Facebook, then pass the selected image will be sent to the servlet for processing.
1.  Upload the file from the local file system to the blobstore and invoke the "Upload" servlet for processing.

1.5.2 Upload.JSP - share an image to Facebook account.

1.  Display the response from the servlet containing the image and the corresponding Dominant Colors from CloudVision.

1. Provide an option to share the image along with the colors to Facebook.

History of Commits

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/com.png)

# 2. Demonstration of Application :-

## 2.1 Home Page of the Application:

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/1.png)

## 2.2 Choose an Image from Facebook:

2.2.1 Click on "Facebook" and then the user can log in to their Facebook account

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/6.png)

2.2.2 After log in to Facebook, User can see their name "Continue as 'Your Username'"

2.2.3 Click on the "Continue as 'Your Username' button, it will redirect to the next page. In that page, user can see all the images they are having in their account. Also, the user can choose an image to merge similar Dominant color image . Also, the user currently has 11 images. The same will be displayed on the Application when I click "countinue as 'username'

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/7.jpeg)
![](https://github.com/Ash1sh7/FacebookExercise/blob/main/8.jpeg)

2.2.4 User can select any photo for processing the colors

2.2.5 After choosing the image when the user clicks on the image, the image will be sent to Google Cloud vision API to generate Dominant colors along with scores. Whichever color return a score of more than 75% will be sent to Google Datastore along with ImageID and ImageUrl. 

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/9.jpeg)

2.2.7 Retrieve the same information from the datastore and display it on the browser. You can post the image on Facebook by clicking Share on Facebook.

### 2.3 Upload an Image from Desktop:

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/1.png)

2.3.1 Here, Users can choose either from Desktop or from Facebook. In this example, I chose an image from desktop

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/2.png)

2.3.2 Google Cloud vision API process the image and Detect Properties to get dominant colors, and colors that have got more than 75% will be sent to Google Datastore with image_id and image_url

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/3.png)
![](https://github.com/Ash1sh7/FacebookExercise/blob/main/4.png)
![](https://github.com/Ash1sh7/FacebookExercise/blob/main/5.png)

# 3. GAE issues and GAE Datastore:

### Issues or modifications made:

We have one issue. If a new image is uploaded then it display the dominant color image and the RGB Values. But when an image which is already present in the datastore is given then it display only RGB values. (It doesn't display the image which has dominant color)

Here are the snapshots of all the entities in the GAE dashboard and datastore:


![](https://github.com/Ash1sh7/FacebookExercise/blob/main/datastore.png)
![](https://github.com/Ash1sh7/FacebookExercise/blob/main/datastore1.png)


### data is stored and retrieved using GAE datastore:

Properties: Name/ID-this is the Key that datastore creates to identify each entities. colors - This holds a JSON String that contains the dominant color data we get back from the Google Vision API. The data property in JSON is an array of Object that holds the values of RGB and the score/percentage of that color in the picture. fb_image_id - this is the id for the current photo. image_url - this is a URL of the image source. user_id - this is the facebook id of who owns this photo.

## 3.1 Google App Engine:

Screenshot showing app usage on the google app engine:
![](https://github.com/Ash1sh7/FacebookExercise/blob/main/appengine.png)

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/instances.png)






# 4.Code:
[Github Code repository path](https://github.com/Ash1sh7/FacebookExercise/tree/main/Project1)

# 5.Java Docs:

[http://csweb01.csueastbay.edu/~dr3929/doc/com/exercisefb/package-summary.html](http://csweb01.csueastbay.edu/~dr3929/doc/com/exercisefb/package-summary.html)

# 6.Developers.Facebook:

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/2.jpeg)

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/3.jpeg)

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/4.jpeg)

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/WhatsApp%20Image%202022-05-02%20at%2010.30.42%20PM.jpeg)

# 7.Report:

## Google Analytics:

### metric 1- provide a graphs/plots/visualizations:

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/report1.png)

### Interpret the metric 1's trends:
It shows users in last 30 minutes also shows used devices.

### Limitation of Metric 1:
Google Analytics works by loading a snippet of javascript code on each page of a website.
When the page is loaded, the code sends a long string of data back to the Google servers to
be processed. Not all browsers allow javascript code to run.

### metric 2- provide a graphs/plots/visualizations:

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/report2.png)

### metric 3- Different Events and their count

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/GA3.png)

### metric 4- provide a Graph for user_engagement

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/GA4.png)