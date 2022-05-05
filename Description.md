 ## Link

[appspot](https://fbex-347106.appspot.com/)

 ## 1.1 Code Repository

[Code Repository](https://github.com/Ash1sh7/FacebookExercise/tree/main/Project1)

 ## 1.2 Project Proposal

[Project Proposal](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/Project%201%20Proposal.pdf)

 ## 1.3 Mock up Interface

[Mock Up Interface](https://github.com/Ash1sh7/FacebookExercise/blob/main/Project1/Mock_up_interface.png)

## 1.4 Java Classes

1.4.1 DetectProperties.Java - This class performs the following task: 1) Invokes Cloud vision API and fetch the Dominant Colors for the images retrieved from Facebook. 2) Store and retrieve image_ID, image_URL, and the labels to/from the Datastore.

1.4.2 Upload.Java - This class performs the following task: 1) Invokes Cloud vision API and fetch the labels for the images uploaded to blobstore from Desktop. 2) Store and retrieve image_ID, image_URL, and the labels to/from the Datastore.

## 1.5 JSP Files

1.5.1 Home.JSP -

1.  Provides an interface to select images either from Facebook or upload from the local file system.
1.  If the user selects an image from Facebook, then pass the selected image will be sent to the servlet for processing.
1.  Upload the file from the local file system to the blobstore and invoke the "Upload" servlet for processing.

1.5.2 Labels.JSP - share an image to Facebook account -

1.  Display the response from the servlet containing the image and the corresponding Dominant Colors from CloudVision.

1. Provide an option to share the image along with the labels converted as hashtags to Facebook.

## History of commit:

![](https://github.com/Ash1sh7/FacebookExercise/blob/main/com.png)