
## 2.1 Home Page of the Application:

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/8.png)

## 2.2 Choose an Image from Facebook:

2.2.1 Click on "Choose from Facebook" and then the user can log in to their Facebook account

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/8.png)

2.2.2 After log in to Facebook, User can see their name "Continue as 'Your Username'"

2.2.3 Click on the "Continue as 'Your Username' button, it will redirect to the next page. In that page, user can see all the images they are having in their account. Also, the user can choose an image to merge similar Dominant color image . Also, the user currently has 10 images. The same will be displayed on the Application when I click "countinue as 'username'

![1](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/1.jpeg)

2.2.4 User can select any photo for processing the labels

2.2.5 After choosing the image when the user clicks on the image, the image will be sent to Google Cloud vision API to generate Dominant colors along with scores. Whichever color return a score of more than 75% will be sent to Google Datastore along with ImageID and ImageUrl. 

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/test1.png)

2.2.7 Retrieve the same information from the datastore and display it on the browser.

### 2.3 Upload an Image from Desktop:

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/6.png)

2.3.1 Here, Users can choose either from Desktop or from Facebook. In this example, I chose an image "images" from desktop

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/7.png)

2.3.2 Google Cloud vision API process the image and Detect Properties to get dominant colors, and colors that have got more than 75% will be sent to Google Datastore with image_id and image_url

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/test1.png)
