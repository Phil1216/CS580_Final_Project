# CS580_Final_Project Philip H Richey

## Training
Training code for my models can be found in the notebook file `FinalProjectTraining.ipynb`. Code within this notebook is further subdivided under several headings, and some analysis is included. 

This file contains several experiments where I determined the best way to fine-tune my models. All models were trained on Google Collab using the L4 GPU.

My dataset can be found on Kaggle [here](https://www.kaggle.com/datasets/gti-upm/leapgestrecog).

The base models that I fine-tune are provided by torchvision.models, and information about them can be found [here](https://docs.pytorch.org/vision/main/models.html).

## Fisher Information Matrix Experiment
Code used to analyze convolutional layers in my fine-tuned models can be found in the notebook file `FinalProjectFIMAnalysis.ipynb`. Code within this nodebook is further subdivided under several headings, and some analysis is included.

## Fine-Tuned Models
My final fine tuned models can be found in the `shuffle0_5_16`, `shuffle1_0_16`, `shuffle1_5_8`, and `shuffle2_0_8` files. The first two numbers indicate the size of the ShuffleNet (ie 0.5x, 1.0x, ect) while the second number indicates the number of epochs they trained for (note that each of them stopped early).

Each file uses a compressed (zipped) format. Pytorch can load these files without as they are. No decompression is necessary.

Weights for Resnet-152 (control model) were too big to store on Github. The file is available upon request.