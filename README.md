# AI Image Colorizer

Colorize your old black & white images using state-of-the-art AI! This project uses DeOldify and Gradio to provide an easy-to-use web interface for image colorization.

---

## Demo

Below is an example of how the model colorizes grayscale images. The left image is the original, and the right image is the colorized output.

<p align="center">
  <img src="samples/before.png" alt="Before" width="45%"/>
  <img src="samples/after.png" alt="After" width="45%"/>
</p>

---

## Features
- Colorize old grayscale images/photos automatically
- Simple web interface powered by Gradio
- Uses DeOldify artistic model for high-quality results

## How to Run
1. **Clone this repository**
2. **Install dependencies:**
	```bash
	pip install -r requirements.txt
	```
3. **Download the model:**
	- Download the model from [Google Drive](https://drive.google.com/file/d/1cdCQiyGcDTOBTC-MPxCP1LlzXckejYWV/view?usp=drive_link)
	- Place the downloaded `.pth` file in the `models/` directory.
4. **Run the app:**
	```bash
	python app.py
	```
5. **Open the Gradio link in your browser and upload your grayscale image!**

---

## Requirements
See `requirements.txt` for all dependencies.

---

## About
This project was created by **Hit Kalariya**.

- [LinkedIn](https://www.linkedin.com/in/hitkalariya/)
- [GitHub](https://github.com/hitkalariya)

If you like this project, feel free to connect or check out my other work!
