\# Multi-Output CNN for CAPTCHA Recognition



A deep learning model built with TensorFlow and Keras that decodes 5-character alphanumeric CAPTCHA images without character segmentation.



\## Model Architecture

\- \*\*Input:\*\* `50 x 200 x 1` grayscale images

\- \*\*Backbone:\*\* 3 Convolutional blocks (`Conv2D` + `MaxPooling2D`) with `BatchNormalization`

\- \*\*Output Heads:\*\* 5 parallel fully connected branches (`Dense` + `Dropout(0.5)`), each predicting one of 36 classes (`a-z`, `0-9`)



\## Results (25 Epochs)

\- \*\*Position 1 Test Accuracy:\*\* \~96.0%

\- \*\*Position 2 Test Accuracy:\*\* \~92.1%

\- \*\*Position 3 Test Accuracy:\*\* \~78.2%

\- \*\*Position 4 Test Accuracy:\*\* \~76.2%

\- \*\*Position 5 Test Accuracy:\*\* \~80.2%



\## Setup \& Usage

1\. Clone the repository:

&#x20;  ```bash

&#x20;  git clone \[https://github.com/tanyaa15/captcha-recognition-cnn.git](https://github.com/tanyaa15/captcha-recognition-cnn.git)

&#x20;  cd captcha-recognition-cnn

