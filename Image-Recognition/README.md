# Image Recognition

This module provides a web interface for traffic sign recognition in images using a deep learning model.

## Features
- Upload images and get traffic sign predictions
- Uses a pre-trained Keras model (`model.h5`)
- Flask-based web interface

## Files
- `app.py`: Flask web app for image upload and prediction
- `main.py`: Main script for training/testing
- `model.h5`: Pre-trained Keras model
- `labels.csv`: Class labels for traffic signs
- `test.py`: Test script
- `Traffic_Sign_Recognition.ipynb`: Jupyter notebook for model development

## Getting Started
1. Install dependencies:
	```sh
	pip install -r requirements.txt
	```
2. Run the app:
	```sh
	python app.py
	```
3. Open your browser at `http://localhost:5000` and upload an image to get traffic sign predictions.

## License
This project is licensed under the MIT License. See [../LICENSE](../LICENSE) for details.