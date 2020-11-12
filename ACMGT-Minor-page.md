## What are my prototypes?

### Gesture Learner
1. A program written in python, that uses the tensorflow library to train a convolutional neural network on a given dataset of images. The point of this program is to train on hand-drawn symbols, train a CNN model, and output a model file in the file type of .onnx (Open Neural Network Exchange, a universal model data type).

### MLVR
2. A Unity game that makes use of the Unity XR Toolkit to make a VR environment, and the use of the barracuda package to make use of the CNN model made using my python prototype. It uses a custom made drawing script and image capturing script to feed the drawn symbol as a texture2D into the CNN model and receives an output depicting which symbol the model predicted it to be. It then gives the appropriate response in the game, in this case, a magic spell.

