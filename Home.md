# Welcome to the Medicare-Project wiki!

_This is the wiki related to the project that a small team of students is working on in hopes to pass the subject._

## Base Idea:

   The project consistst of three elements:

      1. Sensors and a Microcontroller to gather data about a user's body

      2. AI model in order to analyze the collected data and give it back to user in understandable way and 
      provide health adivices based on that information

      3. UI that will allow user to interract with all that

## AI:

It is still not decided completely what model we are going to choose. Online or Offline.

   Usage of Offline model will protect user data and allow AI to work on the phone without internet connection, but that model will be significantly weaker than a true, full-trained model that can't be ran on the regular phone yet. Maybe we will decide on implementing both models and each will work depending on the status of the internet connection (on or off).

   In case of the Offline model will be used an instrument TensorFlow Lite which is created specifically for easy integration of small AI models into the application allowing them to run without internet connection. Problem is that not all models are convertable to TensorFlow Lite and they are not as powerful, but that is still a viable option.

   In case of the Online model we will either use "ML Kit" by Google and their API (Google Cloud Healthcare Natural Language Processing (NLP)) which comes with some instruments for an easy installation or a Hugging Face model "Med42", a model specifically trained for a task like this application needs. In the latter case the creation of an additional API would be needed. 

## Microcontroller

   For a prototype we decided to create a simple step counter with a usage of an accelerometer. As a base we decided to use "Raspberry Pi Pico" microcontroller which can connect to Wi-Fi and Bluetooth devices. 

## UI

   For this project we decided to use MVVM architectural patter (Model - View - ViewModel) because we think that this would make the most sense for this project. 



