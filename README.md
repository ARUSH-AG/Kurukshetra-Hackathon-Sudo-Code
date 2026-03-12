# Kurukshetra-Hackathon-Sudo-Code
Environment Requirements

Python version:

Python 3.9+

Required libraries:

torch
torchvision
numpy
opencv-python
matplotlib
tqdm
pillow
scikit-learn

Install dependencies:

pip install torch torchvision numpy opencv-python matplotlib tqdm pillow scikit-learn

or using conda:

conda install pytorch torchvision matplotlib
pip install opencv-python tqdm pillow scikit-learn
Dataset Structure

The dataset must follow this structure:

Offroad_Segmentation_Training_Dataset/
│
├── train/
│   ├── Color_Images
│   └── Labels
│
└── val/
    ├── Color_Images
    └── Labels

Test images:

Offroad_Segmentation_testImages/

Each image must have a corresponding segmentation mask in the Labels folder.

Running the Model

Navigate to the project directory:

cd Falcon

Run training:

python train_segmentation.py

This will:

Load the pretrained DINOv2 backbone

Train the segmentation head

Perform validation after each epoch

Save the trained model

The trained model will be saved as:

segmentation_head.pth
Testing the Model

To evaluate the trained model on test images:

python test_segmentation.py

This script loads the trained model and generates segmentation predictions.

Visualization

To visualize predictions:

python visualize.py

This will display:

Original image

Predicted segmentation mask

Ground truth mask

Reproducing Final Results

To reproduce the final results:

Install the required dependencies.

Place the dataset in the required directory structure.

Run the training script:

python train_segmentation.py

After training completes, the saved model file:

segmentation_head.pth

can be used for testing and visualization.

Expected Outputs

During training you will see logs like:

Epoch 6/10
train_loss = 0.857
val_acc = 0.694
val_iou = 0.52

Where:

Metric	Description
Train Loss	Training error of the model
Validation Accuracy	Pixel-level classification accuracy
Validation IoU	Intersection over Union for segmentation

Typical values after training:

Pixel Accuracy ≈ 0.65 – 0.80
IoU ≈ 0.45 – 0.65
Dice Score ≈ 0.60 – 0.75
