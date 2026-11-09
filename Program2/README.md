Program 2: Residual vs Plain CNN, Transfer Learning and Grad-CAM on CIFAR-10
Continuous evaluation lab program.
What this program does
Plain vs Residual CNN: two networks of identical depth, one with skip connections.
BatchNorm and data augmentation: ablation runs (no BN, no augmentation) to show their effect.
Transfer learning: pretrained MobileNetV2 on a CIFAR-10 subset, comparing
frozen feature extraction (only the new classifier is trained)
partial fine-tuning (last 4 blocks + classifier are trained)
Visualisation: feature maps of the residual CNN and Grad-CAM heatmaps for both MobileNetV2 models.
How to run
pip install -r requirements.txt
python program2.py
CIFAR-10 downloads automatically into data/ (ignored by git). Settings such as subset size and epochs are at the top of program2.py.
Outputs (saved in results/)
scratch_curves.png: loss and accuracy of plain vs residual CNNs
feature_maps.png: feature maps from the residual CNN
transfer_curves.png: frozen vs partial fine-tuning
gradcam.png: Grad-CAM explanations
summary.json: final numbers
Results
(Fill this in after running, from the printed summary table.)
Model
Test accuracy
Time (s)
Plain + BN + Aug


Residual + BN + Aug


Plain, no BN + Aug


Residual + BN, no Aug


MobileNetV2 frozen


MobileNetV2 partial fine-tuning


Observations
(Write 3 to 4 lines: which was better, and why.)