## What are my prototypes?

### Gesture Learner
1. A program written in python, that uses the tensorflow library to train a convolutional neural network (CNN) on a given dataset of images. The point of this program is to train on hand-drawn symbols, train a CNN model, and output a model file in the file type of .onnx (Open Neural Network Exchange, a universal model data type).

### MLVR
2. A Unity game that makes use of the Unity XR Toolkit to make a VR environment, and the use of the barracuda package to make use of the CNN model made using my python prototype. It uses a custom made drawing script and image capturing script to feed the drawn symbol as a texture2D into the CNN model and receives an output depicting which symbol the model predicted it to be. It then gives the appropriate response in the game, in this case, a magic spell.

## What is the relevance of the prototypes that I made?

The python program was mainly made to learn how neural networks (NN) and machine learning (ML) worked. It provided me with the appropriate knowledge I needed to proceed with my machine learning VR prototype. 

The use of VR is becoming more and more prevalent these years and especially after the pandemic hit. It has become more apparent that training of people for future jobs using VR is starting to sound like a not too distant future. This can be seen with movements like '[the future of work](https://www.mckinsey.com/featured-insights/future-of-work)' starting to become a more widespread idea. Using ML and mixed reality (MR) to train people for jobs in the future. 

Now, what does this actually have to do with my prototype? the prototype presented here today is a crude prototype of a concept that can be applied to many different applications. As hand detection gets better and better with every new generation of MR headset, it will be increasingly useful to have a way of having the program 'understand' the gestures being made. Now my prototype reads a 2D plane with a symbol drawn on it. But with a proficient knowledge of ML, it should be possible to read the hand tracking data provided by the headset and use that as the dataset for the NN. This will allow for extreme flexibility in reading multitudes of different gestures. It could increase the immersion of any MR application and add to the effectiveness of the training programs made using MR.
In terms of games, it can even be used for making an NPC behave according to the player's body/hand language.
