# Traffic Sign Recognition (Image & Video)

This repository contains two main modules for traffic sign recognition:
- **Image-Recognition**: Detects and classifies traffic signs in images using deep learning.
- **Video-Recognition**: Detects traffic lights and recognizes their color in video streams.

## Features
- Deep learning model for traffic sign classification (Keras/TensorFlow, `model.h5`)
- Web app for image upload and prediction (`app.py`)
- Traffic light detection and color recognition in video (`Traffic_Lights_Detection_and_Color_Recognition_Step_by_Step_Complete_Final.ipynb`)
- Easy-to-use web interface (Flask, HTML/CSS/JS)

## Folder Structure
```
Image-Recognition/
    app.py
    labels.csv
    main.py
    model.h5
    README.md
    test.py
    Traffic_Sign_Recognition.ipynb
    static/
        css/
            main.css
        js/
            main.js
    templates/
        base.html
        index.html
    uploads/
Video-Recognition/
    Traffic_Lights_Detection_and_Color_Recognition_Step_by_Step_Complete_Final.ipynb
```

## Getting Started
1. Clone the repository:
   ```sh
   git clone https://github.com/NikhilKartha5/Traffic-Sign-Recognition-Image-Video-.git
   ```
2. Install dependencies:
   ```sh
   pip install -r requirements.txt
   ```
3. Run the web app:
   ```sh
   cd Image-Recognition
   python app.py
   ```
4. Open your browser at `http://localhost:5000` to use the image recognition web app.

## License
This project is licensed under the MIT License. See [LICENSE](../LICENSE) for details.

## Author
- [Nikhil Kartha](https://github.com/NikhilKartha5)
