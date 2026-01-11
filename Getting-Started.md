# Getting Started

This guide shows you how to install and run **LabelOps** step by step.  
If you can copy and paste commands, you can complete this in **under 10 minutes**.

---

## Prerequisites

### System Requirements

You don’t need anything fancy. This is what works best:

**Operating System**
- Linux (Ubuntu 20.04+, Debian 11+, or similar)
- macOS (10.15 or newer)
- Windows 10/11  
  👉 *WSL2 is recommended for Windows users*

**Hardware**
- **CPU**: Any modern CPU (4 cores or more is better)
- **RAM**: 8GB minimum (16GB recommended)
- **GPU** (optional but faster):
  - NVIDIA GPU with CUDA support
  - 4GB or more VRAM
- **Storage**: At least 10GB free

**Software**
- Python 3.8 – 3.11
- pip (comes with Python)
- Git

---

### Check Your Python Version

Open a terminal and run:

```bash
python --version
````

You should see something like:

```
Python 3.10.x
```

If Python is missing or the version is wrong:

* **Ubuntu / Debian**

  ```bash
  sudo apt install python3.10 python3.10-venv
  ```
* **macOS**

  ```bash
  brew install python@3.10
  ```
* **Windows**
  Download Python from **python.org** and install it
  ✔️ Make sure “Add Python to PATH” is checked

---

## Installation

### Option 1: Quick Install (Recommended)

This is the easiest way. Follow the steps **in order**.

```bash
# 1. Download the project
git clone https://github.com/sairam-s0/LabelOps.git
cd LabelOps

# 2. Create a virtual environment
python -m venv venv

# 3. Activate the virtual environment
# Linux / macOS:
source venv/bin/activate
# Windows:
venv\Scripts\activate

# 4. Install required packages
pip install -r requirements.txt

# 5. Check that LabelOps runs
python main.py --help
```

If you see help text and **no errors**, installation worked.

---

### Option 2: Development Install (Only if you plan to edit code)

```bash
pip install -e .
pip install pytest pytest-cov black flake8
```

If you don’t know why you’d need this, **skip it**.

---

## GPU Setup (Optional but Faster)

You can skip this section if you don’t have an NVIDIA GPU.

### Check if a GPU is available

```bash
nvidia-smi
```

If your GPU name appears, you’re good.

---

### Install PyTorch with CUDA support

```bash
pip uninstall torch torchvision

pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
```

Verify CUDA works:

```bash
python -c "import torch; print(torch.cuda.is_available())"
```

Expected output:

```
True
```

---

## First Run

### Download the Base Model

On the **first run**, LabelOps will automatically download a small YOLOv8 model.

```bash
python main.py
```

This takes less than a minute.

The model is saved here:

```
models/yolov8n.pt
```

---

### Confirm Everything Works

If installation is successful, you should see:

* ✅ A window titled **LabelOps v2.3**
* ✅ A **Load Images** button
* ✅ No red error messages in the terminal

If the window opens, you’re done.

---

## Project Structure (What the Files Mean)

After setup, your folder will look like this:

```
LabelOps/
├── main.py          # Starts the app
├── requirements.txt
├── src/             # Core logic
├── models/          # Saved models
├── data/            # Your images go here
├── labels.json      # Created automatically
└── class_mapping.yaml
```

You normally only touch:

* `data/`
* the GUI

Everything else is handled for you.

---

## Common Problems (and Fixes)

### PyQt6 not found

```bash
pip install PyQt6
```

---

### CUDA out of memory

This is normal on smaller GPUs.
LabelOps will switch to CPU automatically.

---

### Ray fails to start

```bash
pip install --upgrade ray
```

Still broken?
LabelOps will still work with slower, single-process training.

---

### Windows symlink error

Run the terminal as **Administrator**
or enable **Developer Mode** in Windows settings.

---

## Next Steps

Now you’re ready to actually use LabelOps:

1. **[[Quick Start Tutorial](https://chatgpt.com/c/Quick-Start-Tutorial)](Quick-Start-Tutorial)** — hands-on demo
2. **[[Core Concepts](https://chatgpt.com/c/Core-Concepts)](Core-Concepts)** — why this works
3. **[[Labeling Workflow](https://chatgpt.com/c/Labeling-Workflow)](Labeling-Workflow)** — how to label efficiently

---

## Optional Configuration

### Change Entropy Threshold

Default is `0.6`.

```python
ENTROPY_THRESHOLD = 0.6
```

* Lower → more manual review
* Higher → more auto-accept

---

### Change Training Frequency

Default is `30` manual labels.

```python
TRAINING_QUEUE_THRESHOLD = 30
```

---

## Updating LabelOps

```bash
cd LabelOps
git pull origin main
pip install -r requirements.txt --upgrade
```

---

## Uninstalling

```bash
deactivate
cd ..
rm -rf LabelOps
```

---

## Getting Help

* Problems? → [[Troubleshooting & FAQ](https://chatgpt.com/c/Troubleshooting-and-FAQ)](Troubleshooting-and-FAQ)
* Bugs? → GitHub Issues

---

**Next step:** Go to the **[[Quick Start Tutorial](https://chatgpt.com/c/Quick-Start-Tutorial)](Quick-Start-Tutorial)** and start labeling.

```

---

