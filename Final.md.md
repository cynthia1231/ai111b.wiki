# Face Recognition
Refer to _face-attendance-system_  _face_recognition_  
This is part of the my independent study in **Face Recognition**,  
I want to make a more complete record.

***

[face_recognition](https://github.com/ageitgey/face_recognition) is a powerful, simple and easy-to-use face recognition open source project with complete development documents and application cases, especially it is compatible with Raspberry Pi.

Recognize and manipulate faces from Python or from the command line with the world's simplest face recognition library.  
Built using [dlib](http://dlib.net/)'s state-of-the-art face recognition built with deep learning. The model has an accuracy of 99.38% on the [Labeled Faces in the Wild](http://vis-www.cs.umass.edu/lfw/) benchmark.  
This also provides a simple ```face_recognition``` command line tool that lets you do face recognition on a folder of images from the command line!

## Feature 
1. Find faces in pictures
> Find all the faces that appear in a picture
```py
import face_recognition
image = face_recognition.load_image_file("your_file.jpg")
face_locations = face_recognition.face_locations(image)
```
2. Find and manipulate facial features in pictures
> Get the locations and outlines of each person's eyes, nose, mouth and chin.
```py
import face_recognition
image = face_recognition.load_image_file("your_file.jpg")
face_landmarks_list = face_recognition.face_landmarks(image)
```
3. Identify faces in pictures
> Recognize who appears in each photo.
```py
import face_recognition
known_image = face_recognition.load_image_file("biden.jpg")
unknown_image = face_recognition.load_image_file("unknown.jpg")

biden_encoding = face_recognition.face_encodings(known_image)[0]
unknown_encoding = face_recognition.face_encodings(unknown_image)[0]

results = face_recognition.compare_faces([biden_encoding], unknown_encoding)
```

You can even use this library with other Python libraries to do real-time face recognition:  
See [this example](https://github.com/ageitgey/face_recognition/blob/master/examples/facerec_from_webcam_faster.py) for the code.

## Installation
### Requirements
> * Python 3.3+ or Python 2.7
> * macOS or Linux (Windows not officially supported, but might work)
### Options
First, make sure you have dlib already installed with Python bindings:

[How to install dlib from source on macOS or Ubuntu](https://gist.github.com/ageitgey/629d75c1baac34dfa5ca2a1928a7aeaf)  
Then, make sure you have cmake installed:
```py
brew install cmake
```
Finally, install this module from pypi using pip3 (or pip2 for Python 2):
```py
pip3 install face_recognition
```
## [CODE](https://github.com/cyncyn23/ai111b/tree/main/Final)
### Directions
Main window has three button (login, logout, new user registration)  
Press Register button will pop up the screenshot selfie and ask the user to enter the user name  
then, Jump out of the message box to complete the registration  
Press the login button, and a login message box will pop up if the identification is successful. Unrecognized, a prompt box will pop up to remind  you. Press the login button, and a login message box will pop up if the identification is successful.  
```Log,txt``` record login dynamics  
```Db folder(.pickle)``` Store registered user data  

## REFERANCE
[YouTube I](https://www.youtube.com/watch?v=z_dbnYHAQYg)  
[face-attendance-system](https://github.com/computervisioneng/face-attendance-system)  
[face_recognition](https://github.com/ageitgey/face_recognition)  
[Opencv_face_recognition](https://opencv.org/opencv-face-recognition/)
