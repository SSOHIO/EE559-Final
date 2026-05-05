# EE559-Final

The archive folder should be in the same folder with all training scripts.<br />
Train data are stored in /archieve/Training and test data are stored in /archieve/Testing.<br />
There are four models, CNN.ipynb, CNN_AUG.ipynb, ResNet.ipynb, and VGG16.ipynb.<br />
The CNN.ipynb stores the baseline model, where we built the basic CNN model with only two layers and no finetune methods applied.<br />
The CNN_AUG.ipynb stores the finetuned model with l2 regularization, learning rate decay, and early stop.<br />
The VGG16.ipynb and ResNet.ipynb stores the pre-trained model from PyTorch.<br />

## Instructions
Make sure install all packages in requirements.txt. Run corresponding model ipynb files.