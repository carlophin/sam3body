# sam3body

[![PyPI version](https://badge.fury.io/py/sam3body.svg)](https://badge.fury.io/py/sam3body)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

**sam3body** is a simple, robust, and cross-platform Python wrapper for Meta's [SAM 3D Body](https://ai.meta.com/sam3d/) model [web:4][web:6]. It enables state-of-the-art 3D human body reconstruction from single images without the complexity of CUDA requirements or platform-specific rendering dependencies.

> 🎯 **Built for developers**: Clean API, comprehensive documentation, and production-ready code.

---

## ✨ Features

- 🚀 **Easy Installation**: No complex dependencies or CUDA requirements
- 💻 **Cross-Platform**: Works on Windows, macOS (including Apple Silicon), and Linux
- 🎨 **Multiple Visualization Options**: Plotly (interactive), Matplotlib (static), or export to standard formats
- ⚡ **Batch Processing**: Efficient processing of multiple images with progress tracking
- 🔧 **Flexible**: CPU, CUDA, and MPS (Apple Silicon) support with automatic device detection
- 📦 **Smart Model Management**: Automatic download from Hugging Face with caching
- 🎭 **Complete Body Reconstruction**: Full body including pose, hands, and feet (70 keypoints) [web:5][web:28]

---
