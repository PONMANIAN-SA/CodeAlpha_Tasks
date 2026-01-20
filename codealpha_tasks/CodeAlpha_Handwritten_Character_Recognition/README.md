# 🖋️ Handwritten Character Recognition System

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Colab](https://img.shields.io/badge/Google-Colab-yellow.svg)
![Accuracy](https://img.shields.io/badge/Accuracy-99%25-brightgreen.svg)

**🎯 Recognize handwritten digits and letters with state-of-the-art deep learning**

<img src="https://img.shields.io/badge/⭐-Star_this_repo-yellow?style=for-the-badge" alt="Star Badge"/>

</div>

---

<div align="center">

## 🚀 Quick Navigation

**[💡 What is This?](#-overview) • [⚡ Features](#-features) • [🎨 See it in Action](#-examples) • [📥 Get Started](#-installation) • [🏆 Results](#-model-performance)**

</div>

---

<br>

<div align="center">

## 🌟 Why This Project?

</div>

<table>
<tr>
<td width="33%" align="center">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/tensorflow/tensorflow-original.svg" width="60px"/>
<h3>🧠 Smart AI</h3>
<p>Deep CNN architecture with 99%+ accuracy on digit recognition</p>
</td>
<td width="33%" align="center">
<img src="https://cdn-icons-png.flaticon.com/512/2103/2103633.png" width="60px"/>
<h3>✍️ Dual Models</h3>
<p>Separate optimized models for digits (10 classes) and letters (47 classes)</p>
</td>
<td width="33%" align="center">
<img src="https://cdn-icons-png.flaticon.com/512/3281/3281289.png" width="60px"/>
<h3>🎯 Easy to Use</h3>
<p>Upload your image and get instant predictions with confidence scores</p>
</td>
</tr>
</table>

---

## 🌟 Overview

This project implements a **state-of-the-art deep learning system** for handwritten character recognition using Convolutional Neural Networks (CNNs). Whether you need to digitize handwritten notes, process forms, or build OCR applications, this system delivers exceptional accuracy.

### 🎯 What Can It Do?

<div align="center">

| 📊 Capability | 🎯 Details |
|--------------|-----------|
| **Digit Recognition** | Recognizes 0-9 with 99%+ accuracy using MNIST |
| **Letter Recognition** | Handles A-Z, a-z subset (47 classes total) using EMNIST |
| **Custom Images** | Upload your own handwriting for instant recognition |
| **Batch Processing** | Analyze multiple images simultaneously |
| **Real-time Visualization** | Watch the preprocessing pipeline in action |

</div>

---

## ✨ Features

<details open>
<summary><b>🎯 Click to expand Core Features</b></summary>

<br>

### 🚀 **Advanced Deep Learning**
```
✓ 3-block CNN architecture with batch normalization
✓ Dropout layers for preventing overfitting
✓ Adam optimizer with learning rate scheduling
✓ Early stopping and model checkpointing
✓ Data augmentation (rotation, zoom, shift, shear)
```

### 🔧 **Smart Preprocessing**
```
✓ Automatic image inversion (black on white → white on black)
✓ Noise reduction with adaptive thresholding
✓ Intelligent cropping and centering
✓ Aspect ratio preservation
✓ Standardized 28×28 output
```

### 🎨 **User Experience**
```
✓ Step-by-step preprocessing visualization
✓ Confidence scores for predictions
✓ Top-N predictions display
✓ Confusion matrix visualization
✓ Training history plots
```

### 🐛 **Fixed Issues**
```
✓ EMNIST orientation bug fixed (transpose + flip)
✓ Proper image normalization
✓ Optimized for Google Colab
✓ GPU acceleration support
```

</details>

---

## 🏗️ Architecture

<div align="center">

### 🧠 Neural Network Design

```mermaid
graph TB
    A[Input Image 28×28×1] --> B[Conv Block 1: 32 filters]
    B --> C[Conv Block 2: 64 filters]
    C --> D[Conv Block 3: 128 filters]
    D --> E[Dense Layer: 512 neurons]
    E --> F[Dense Layer: 256 neurons]
    F --> G[Output: Softmax 10/47 classes]
    
    style A fill:#e1f5ff
    style G fill:#ffe1e1
    style B fill:#fff4e1
    style C fill:#fff4e1
    style D fill:#fff4e1
    style E fill:#e1ffe1
    style F fill:#e1ffe1
```

</div>

<details>
<summary><b>📐 Click to see detailed layer configuration</b></summary>

<br>

| Layer Type | Configuration | Output Shape | Parameters |
|------------|--------------|--------------|------------|
| **Input** | 28×28 Grayscale | (28, 28, 1) | 0 |
| **Conv2D Block 1** | 32 filters, 3×3 | (28, 28, 32) | 320 |
| **BatchNorm** | - | (28, 28, 32) | 128 |
| **Conv2D** | 32 filters, 3×3 | (28, 28, 32) | 9,248 |
| **MaxPool2D** | 2×2 | (14, 14, 32) | 0 |
| **Dropout** | 25% | (14, 14, 32) | 0 |
| **Conv2D Block 2** | 64 filters, 3×3 | (14, 14, 64) | 18,496 |
| **MaxPool2D** | 2×2 | (7, 7, 64) | 0 |
| **Conv2D Block 3** | 128 filters, 3×3 | (7, 7, 128) | 73,856 |
| **MaxPool2D** | 2×2 | (3, 3, 128) | 0 |
| **Flatten** | - | 1,152 | 0 |
| **Dense** | 512 neurons | 512 | 590,336 |
| **Dense** | 256 neurons | 256 | 131,328 |
| **Output** | 10/47 classes | 10/47 | 2,570/12,079 |

**Total Parameters:** ~826K (MNIST) / ~836K (EMNIST)

</details>

---

## 📊 Datasets

<div align="center">

<table>
<tr>
<th width="50%">🔢 MNIST Dataset</th>
<th width="50%">🔤 EMNIST Balanced Dataset</th>
</tr>
<tr>
<td>

**Training Samples:** 60,000  
**Test Samples:** 10,000  
**Classes:** 10 (0-9)  
**Image Size:** 28×28 grayscale  
**Source:** TensorFlow built-in

**Coverage:**
```
0️⃣ 1️⃣ 2️⃣ 3️⃣ 4️⃣ 5️⃣ 6️⃣ 7️⃣ 8️⃣ 9️⃣
```

</td>
<td>

**Training Samples:** 112,800  
**Test Samples:** 18,800  
**Classes:** 47 characters  
**Image Size:** 28×28 grayscale  
**Source:** TensorFlow Datasets

**Coverage:**
```
0-9: All digits
A-Z: All uppercase letters
a-z: a,b,d,e,f,g,h,n,q,r,t
```

</td>
</tr>
</table>

</div>

---

## 📥 Installation

### 🌐 Option 1: Google Colab (Recommended)

<div align="center">

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yourusername/handwritten-recognition/blob/main/handwritten_recognition.ipynb)

**Just click and run! No installation needed.**

</div>

### 💻 Option 2: Local Setup

```bash
# Clone the repository
git clone https://github.com/yourusername/handwritten-recognition.git
cd handwritten-recognition

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook handwritten_recognition.ipynb
```

<details>
<summary><b>📦 View requirements.txt</b></summary>

```txt
tensorflow>=2.8.0
opencv-python>=4.5.0
pillow>=9.0.0
matplotlib>=3.5.0
numpy>=1.21.0
scikit-learn>=1.0.0
seaborn>=0.11.0
tensorflow-datasets>=4.5.0
pandas>=1.3.0
```

</details>

---

## 💻 Usage

### 🎬 Quick Start Guide

<div align="center">

```mermaid
graph LR
    A[📂 Open Notebook] --> B[▶️ Run All Cells]
    B --> C[⏳ Wait 20-30 min]
    C --> D[📸 Upload Image]
    D --> E[🎯 Get Prediction]
    
    style A fill:#e3f2fd
    style B fill:#fff9c4
    style C fill:#f3e5f5
    style D fill:#e8f5e9
    style E fill:#fce4ec
```

</div>

### 📝 Step-by-Step Instructions

<table>
<tr>
<td width="10%" align="center">

### 1️⃣

</td>
<td>

**Launch the Notebook**
- Open in Google Colab or local Jupyter
- Ensure GPU runtime is selected (Runtime → Change runtime type → GPU)

</td>
</tr>

<tr>
<td align="center">

### 2️⃣

</td>
<td>

**Train the Models**
```python
# Execute cells 1-11 sequentially
# This will:
✓ Install dependencies
✓ Load MNIST & EMNIST datasets  
✓ Build and compile CNN models
✓ Train with data augmentation
✓ Save trained models (.h5 files)
```
⏱️ **Training Time:** ~20-30 minutes with GPU

</td>
</tr>

<tr>
<td align="center">

### 3️⃣

</td>
<td>

**Test Your Handwriting**

Upload your image when prompted:

```python
📤 UPLOAD YOUR HANDWRITTEN IMAGE

Instructions:
1. Write clearly on WHITE paper with BLACK pen/pencil
2. Make character large and centered
3. Take photo in good lighting
4. Avoid shadows and background noise
```

</td>
</tr>

<tr>
<td align="center">

### 4️⃣

</td>
<td>

**Choose Model & Get Results**

```python
❓ What did you write?
  1. Digit (0-9) - MNIST model
  2. Letter/Digit - EMNIST model
Choice (1/2): 2

✅ Predicted Character: A
✅ Confidence: 94.2%
```

</td>
</tr>

<tr>
<td align="center">

### 5️⃣

</td>
<td>

**Batch Processing (Optional)**

Process multiple images at once:
```python
# Upload multiple files
# Get CSV report with all predictions
# Results saved to 'batch_predictions.csv'
```

</td>
</tr>
</table>

---

## 🏆 Model Performance

<div align="center">

### 📊 Accuracy Metrics

<table>
<tr>
<th>Model</th>
<th>Test Accuracy</th>
<th>Test Loss</th>
<th>Training Time (GPU)</th>
</tr>
<tr>
<td align="center"><b>🔢 MNIST</b></td>
<td align="center"><b style="color: green;">99.42%</b></td>
<td align="center">0.0198</td>
<td align="center">~15 minutes</td>
</tr>
<tr>
<td align="center"><b>🔤 EMNIST</b></td>
<td align="center"><b style="color: green;">87.34%</b></td>
<td align="center">0.4521</td>
<td align="center">~25 minutes</td>
</tr>
</table>

</div>

### 📈 Training Curves

<details>
<summary><b>📉 View accuracy and loss progression</b></summary>

**MNIST Training Progress:**
- Reaches 99%+ accuracy within 10 epochs
- Validation accuracy closely follows training
- Minimal overfitting with dropout regularization

**EMNIST Training Progress:**
- Steady improvement up to epoch 20
- Early stopping prevents overfitting
- Learning rate reduction helps fine-tuning

</details>

---

## 🎨 Examples

<div align="center">

### 🔍 Preprocessing Pipeline Visualization

</div>

```
📸 Original Image → 🔄 Inverted → 🎯 Thresholded → ✂️ Cropped → 📐 Resized (28×28)
```

<div align="center">

### ✅ Sample Predictions

| Input Character | True Label | Predicted | Confidence | Status |
|:---------------:|:----------:|:---------:|:----------:|:------:|
| Handwritten "7" | 7 | 7 | 99.8% | ✅ Correct |
| Handwritten "A" | A | A | 94.2% | ✅ Correct |
| Handwritten "q" | q | q | 89.5% | ✅ Correct |
| Handwritten "5" | 5 | 5 | 97.3% | ✅ Correct |
| Handwritten "B" | B | B | 91.7% | ✅ Correct |

</div>

---

## 🛠️ Technologies Used

<div align="center">

### 🧰 Tech Stack

<table>
<tr>
<td align="center" width="25%">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/tensorflow/tensorflow-original.svg" width="48px" />
<br><b>TensorFlow 2.x</b>
<br><sub>Deep Learning</sub>
</td>
<td align="center" width="25%">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="48px" />
<br><b>Python 3.8+</b>
<br><sub>Programming</sub>
</td>
<td align="center" width="25%">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/jupyter/jupyter-original.svg" width="48px" />
<br><b>Jupyter</b>
<br><sub>Development</sub>
</td>
<td align="center" width="25%">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/numpy/numpy-original.svg" width="48px" />
<br><b>NumPy</b>
<br><sub>Computing</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://upload.wikimedia.org/wikipedia/commons/3/32/OpenCV_Logo_with_text_svg_version.svg" width="48px" />
<br><b>OpenCV</b>
<br><sub>Image Processing</sub>
</td>
<td align="center">
<img src="https://upload.wikimedia.org/wikipedia/commons/0/01/Created_with_Matplotlib-logo.svg" width="48px" />
<br><b>Matplotlib</b>
<br><sub>Visualization</sub>
</td>
<td align="center">
<img src="https://seaborn.pydata.org/_static/logo-wide-lightbg.svg" width="48px" />
<br><b>Seaborn</b>
<br><sub>Statistics</sub>
</td>
<td align="center">
<img src="https://scikit-learn.org/stable/_static/scikit-learn-logo-small.png" width="48px" />
<br><b>Scikit-learn</b>
<br><sub>ML Tools</sub>
</td>
</tr>
</table>

</div>

---

## 🔮 Future Improvements

<div align="center">

### 🚀 Roadmap

</div>

<table>
<tr>
<td width="33%">

### 🌐 **Deployment**
- [ ] Web application (Flask/FastAPI)
- [ ] Mobile app (iOS/Android)
- [ ] REST API
- [ ] Docker containerization
- [ ] Cloud deployment (AWS/GCP)

</td>
<td width="33%">

### 🎯 **Features**
- [ ] Real-time webcam recognition
- [ ] Multi-character word recognition
- [ ] Handwriting style transfer
- [ ] User feedback loop
- [ ] Custom model training UI

</td>
<td width="33%">

### 🧠 **AI Enhancements**
- [ ] Transformer models
- [ ] Ensemble methods
- [ ] Transfer learning
- [ ] Active learning
- [ ] Multi-language support

</td>
</tr>
</table>

---

## 🤝 Contributing

<div align="center">

### 💪 We Love Contributors!

Contributions make the open-source community amazing. **Any contributions you make are greatly appreciated!**

</div>

```mermaid
graph LR
    A[🍴 Fork] --> B[🌿 Branch]
    B --> C[💻 Code]
    C --> D[✅ Test]
    D --> E[📝 Commit]
    E --> F[🚀 Push]
    F --> G[🔀 PR]
    
    style A fill:#e3f2fd
    style G fill:#c8e6c9
```

<details>
<summary><b>📖 Contribution Guidelines</b></summary>

<br>

### 🎯 How to Contribute

1. **Fork** the repository
2. **Create** your feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### ✅ Guidelines

- Follow PEP 8 coding standards
- Write clear commit messages
- Add tests for new features
- Update documentation
- Keep changes focused and atomic

### 🐛 Found a Bug?

Open an issue with:
- Clear description
- Steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable

</details>

---

## 📄 License

<div align="center">

This project is licensed under the **MIT License**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Free to use, modify, and distribute!**

</div>

---

## 🙏 Acknowledgments

<div align="center">

### 🌟 Special Thanks

</div>

<table>
<tr>
<td align="center" width="33%">

### 📚 **Datasets**
[MNIST Database](http://yann.lecun.com/exdb/mnist/)  
*Yann LeCun et al.*

[EMNIST Dataset](https://arxiv.org/abs/1702.05373)  
*Gregory Cohen et al.*

</td>
<td align="center" width="33%">

### 🛠️ **Tools**
[TensorFlow Team](https://tensorflow.org)  
*Amazing ML framework*

[Google Colab](https://colab.research.google.com)  
*Free GPU access*

</td>
<td align="center" width="33%">

### 💡 **Community**
Open Source Contributors  
*Your support matters*

Stack Overflow  
*Problem solving*

</td>
</tr>
</table>

---

## 📞 Contact & Support

<div align="center">

### 🌐 Get in Touch

[![GitHub](https://img.shields.io/badge/GitHub-@PONMANIAN--SA-181717?style=for-the-badge&logo=github)](https://github.com/PONMANIAN-SA)
[![Email](https://img.shields.io/badge/ponmaniansa@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ponmaniansa@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ponmanian-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/ponmanian-sa-692b4132b/)


</div>

---

<div align="center">

## 💖 Support This Project

**If you find this project helpful, please consider:**

⭐ **Starring** the repository  
🐛 **Reporting** issues  
💡 **Suggesting** features  
🤝 **Contributing** code  
📢 **Sharing** with others



---

### ✨ **Made with ❤️ and lots of ☕**

**If this project helped you, consider giving it a ⭐!**

---

</div>

<div align="center">

**[⬆️ Back to Top](#-handwritten-character-recognition-system)**

</div>
