# Getting Started

This guide will help you install and configure LabelOps on your system in under 10 minutes.

## Prerequisites

### System Requirements

**Operating System:**
- Linux (Ubuntu 20.04+, Debian 11+, or similar)
- macOS (10.15+)
- Windows 10/11 (with WSL2 recommended)

**Hardware:**
- **CPU**: Modern multi-core processor (4+ cores recommended)
- **RAM**: 8GB minimum, 16GB recommended
- **GPU**: Optional but recommended for faster training
  - NVIDIA GPU with CUDA support (compute capability 3.5+)
  - 4GB+ VRAM recommended
- **Storage**: 10GB free space (for models and data)

**Software:**
- Python 3.8, 3.9, 3.10, or 3.11
- pip (Python package manager)
- Git (for cloning the repository)

### Check Your Python Version

```bash
python --version
# Should output: Python 3.8.x, 3.9.x, 3.10.x, or 3.11.x
```

If you don't have Python installed or need a different version:
- **Ubuntu/Debian**: `sudo apt install python3.10 python3.10-venv`
- **macOS**: `brew install python@3.10`
- **Windows**: Download from [[python.org](https://www.python.org/downloads/)](https://www.python.org/downloads/)

---

## Installation

### Option 1: Quick Install (Recommended)

```bash
# 1. Clone the repository
git clone https://github.com/sairam-s0/LabelOps.git
cd LabelOps

# 2. Create a virtual environment
python -m venv venv

# 3. Activate the virtual environment
# On Linux/macOS:
source venv/bin/activate
# On Windows:
venv\Scripts\activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Verify installation
python main.py --help
```

### Option 2: Development Install

If you plan to modify the code:

```bash
# Clone and setup as above, then:
pip install -e .  # Editable install

# Install development dependencies
pip install pytest pytest-cov black flake8
```

---

## GPU Setup (Optional)

If you have an NVIDIA GPU, install CUDA support for faster training:

### Check GPU Availability

```bash
# Install nvidia-smi (if not already installed)
nvidia-smi

# You should see your GPU listed
```

### Install PyTorch with CUDA

```bash
# Uninstall CPU-only PyTorch
pip uninstall torch torchvision

# Install CUDA-enabled PyTorch (example for CUDA 11.8)
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118

# Verify GPU is detected
python -c "import torch; print(f'CUDA available: {torch.cuda.is_available()}')"
```

**Expected output**: `CUDA available: True`

For other CUDA versions, see [[PyTorch installation guide](https://pytorch.org/get-started/locally/)](https://pytorch.org/get-started/locally/).

---

## Verify Installation (Automated Testing)

Before using LabelOps, we **highly recommend** running the automated test suite to verify everything is working correctly.

### Run Automated Tests

**Linux/Mac:**
```bash
chmod +x run_tests.sh
./run_tests.sh
```

**Windows:**
```batch
run_tests.bat
```

**Or manually:**
```bash
python test_system.py
```

### Understanding Test Results

The test suite validates 26+ components and provides a grade:

**Exit Codes:**
- `0` - ✅ **ALL TESTS PASSED** - System is production-ready
- `1` - ⚠️ **PARTIAL PASS** - System works but has warnings (e.g., no GPU)
- `2` - ❌ **CRITICAL FAILURE** - System not ready to use

**Grading System:**
- **A (90-100%)** - Excellent, all features working
- **B (75-89%)** - Good, minor limitations (usually no GPU)
- **C (60-74%)** - Functional, significant limitations
- **F (<60%)** - System not usable, critical failures

### Example Test Output

**With GPU:**
```
Testing: GPU/CUDA availability... ✓ PASS
  GPU: NVIDIA GeForce RTX 3080
  CUDA Version: 11.8
  
Testing: Ray GPU Mode... ✓ PASS
  Ray can use GPU for training
  
Overall Score: 2400/2600 (92.3%)
Grade: A

✓ SYSTEM READY FOR PRODUCTION
```

**CPU Only (still works!):**
```
Testing: GPU/CUDA availability... ⚠ WARNING
  No GPU detected (CPU mode will be used)
  Training will be slower on CPU
  
Testing: Ray CPU Mode... ✓ PASS
  Ray working in CPU mode
  
Overall Score: 2100/2600 (80.8%)
Grade: B

✓ SYSTEM FUNCTIONAL (CPU mode)
```

### What Gets Tested

The automated test suite checks:

**Phase 1: Environment (4 tests)**
- Requirements file exists
- Dependencies installable
- Python version compatibility
- System requirements

**Phase 2: Core Dependencies (4 tests)**
- NumPy (array operations)
- Pillow (image processing)
- PyQt6 (GUI framework)
- Ultralytics (YOLO)

**Phase 3: Hardware (2 tests)**
- GPU detection and CUDA
- Hardware capabilities

**Phase 4: Ray Framework (4 tests)**
- Ray import and initialization
- CPU mode functionality
- GPU mode (if available)
- Actor communication

**Phase 5: YOLO Model (3 tests)**
- Model download (~6MB)
- Inference on test image
- Class name extraction

**Phase 6: Core Modules (5 tests)**
- DataManager (label persistence)
- ModelManager (versioning)
- ReplayBuffer (catastrophic forgetting prevention)
- ShadowTrainer (background training)
- TrainingOrchestrator (workflow coordination)

**Phase 7: GUI Components (2 tests)**
- Window initialization (headless mode)
- Dialog components

**Phase 8: Integration (2 tests)**
- End-to-end labeling workflow
- Training pipeline simulation

**Total: 26 tests = ~2600 points possible**

### Test Report

After testing, you'll get two outputs:

**1. Console Output (real-time feedback)**
```
Testing: NumPy import... ✓ PASS NumPy 1.24.3
Testing: PyQt6 GUI framework... ✓ PASS PyQt6 6.4.0
Testing: YOLO model download... ✓ PASS Model ready
Testing: DataManager... ✓ PASS Labels saved/loaded
...
```

**2. JSON Report (`test_report.json`)**
```json
{
  "timestamp": "2024-01-15T10:30:00",
  "total_score": 2400,
  "max_score": 2600,
  "percentage": 92.3,
  "grade": "A",
  "has_gpu": true,
  "has_ray": true,
  "exit_code": 0,
  "tests": [...]
}
```

### First Manual Run (After Tests Pass)

Once tests pass, launch the application:

```bash
python main.py
```

You should see the LabelOps GUI window open with:

✅ Window title: "LabelOps v2.3"  
✅ "Load Images" button visible  
✅ No error messages in terminal  
✅ YOLO model already downloaded (from tests)  

---

## Project Structure

After installation, your directory should look like this:

```
LabelOps/
├── main.py                  # Application entry point
├── requirements.txt         # Python dependencies
├── README.md               # Project documentation
├── src/                    # Source code
│   ├── core/              # Core components
│   │   ├── data_manager.py
│   │   ├── model_manager.py
│   │   ├── inference.py
│   │   ├── entropy.py
│   │   ├── training_orchestrator.py
│   │   ├── shadow_trainer.py
│   │   └── replay_buffer.py
│   └── features/          # Feature modules
│       └── manual.py
├── models/                # Model storage (created on first run)
│   ├── yolov8n.pt        # Base YOLO model
│   ├── active_model.pt   # Symlink to current model
│   └── versions/         # Model version history
├── data/                 # Your image datasets (you create this)
├── labels.json          # Labeled data (created automatically)
└── class_mapping.yaml   # Class definitions (created automatically)
```

---

## Common Installation Issues

### Issue: Test Suite - `ModuleNotFoundError: No module named 'ray'`

**Solution**: Ray is optional but recommended for background training
```bash
pip install ray
# System works without Ray, just no async training
```

**Note:** The test suite will give you a **B grade** without Ray, which is still perfectly functional!

### Issue: Test Suite - `ModuleNotFoundError: No module named 'PyQt6'`

**Solution**: Install PyQt6 separately
```bash
pip install PyQt6
```

### Issue: Test Suite - `CUDA out of memory` when running GPU tests

**Solution**: This is normal if GPU VRAM is limited. The system will automatically fall back to CPU.
```bash
# Tests will pass with CPU mode - Grade B is fine!
# No action needed
```

### Issue: Test Suite - GPU not detected but I have one

**Cause:** PyTorch installed without CUDA support

**Solution:** Install CUDA-enabled PyTorch
```bash
# Uninstall CPU-only version
pip uninstall torch torchvision

# Install CUDA version (example for CUDA 11.8)
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118

# Verify
python -c "import torch; print(f'CUDA available: {torch.cuda.is_available()}')"

# Re-run tests
python test_system.py
```

For other CUDA versions, visit [[PyTorch installation guide](https://pytorch.org/get-started/locally/)](https://pytorch.org/get-started/locally/).

### Issue: Tests timeout or hang

**Solution**: Increase timeout (first YOLO download can take time)
```bash
# Ensure stable internet connection
# Wait up to 5-10 minutes for first run (YOLO model download)
# Subsequent runs will be much faster
```

### Issue: Application - `CUDA out of memory` during labeling

**Solution**: The system will automatically fall back to CPU. Or reduce image size.

### Issue: Ray fails to initialize

**Solution**: Ray might have issues on some systems. Try:
```bash
pip install --upgrade ray
# Or disable Ray (uses serial training):
# Edit main.py and comment out Ray imports
```

### Issue: Application - Permission denied when creating symlink (Windows)

**Solution**: Run as administrator or enable Developer Mode in Windows Settings.

**Alternative:** The test suite will catch this issue early!

---

## Sharing with Others / Testing on Friend's Computer

### Quick Test Instructions (for non-technical users)

Give these simple instructions to anyone testing your installation:

1. **Download and extract** the LabelOps project folder
2. **Open terminal/command prompt** in that folder
3. **Run the test script:**
   - **Windows**: Double-click `run_tests.bat`
   - **Mac/Linux**: Run `./run_tests.sh` in terminal
4. **Wait 2-5 minutes** (downloads YOLO model on first run)
5. **Share the result:**
   - ✅ Final grade (A, B, C, or F)
   - ✅ GPU status (detected or not)
   - ✅ Any error messages

### What Results Mean

**Grade A (90-100%)**: ✅ Perfect! Everything works including GPU  
**Grade B (75-89%)**: ✅ Good! Works fine, just no GPU (slightly slower training)  
**Grade C (60-74%)**: ⚠️ Functional but with limitations  
**Grade F (<60%)**: ❌ Critical issues - share `test_report.json` file

### Re-running Tests

Tests can be run **multiple times** safely:
- Temporary files auto-cleaned
- No impact on project files
- Ray properly shut down after each run

---

## Verifying Everything Works

After installation and tests pass, verify core functionality:

### 1. Check Python Version
```bash
python --version
# Should output: Python 3.8.x, 3.9.x, 3.10.x, or 3.11.x
```

### 2. Run Automated Tests (Recommended)
```bash
# This is the BEST way to verify installation
python test_system.py

# Expected: Grade A or B = Ready to use!
```

### 3. Manual Verification (if needed)
```bash
# Check GPU availability
python -c "import torch; print(f'CUDA available: {torch.cuda.is_available()}')"

# Check Ray
python -c "import ray; ray.init(); print('Ray OK'); ray.shutdown()"

# Check GUI
python main.py  # Should open window
```

---

## Next Steps

Now that LabelOps is installed:

1. **[[Run the Quick Start Tutorial](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial)](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial)** - 10-minute hands-on demo
2. **[[Understand Core Concepts](https://github.com/sairam-s0/LabelOps/wiki/Core-Concepts)](https://github.com/sairam-s0/LabelOps/wiki/Core-Concepts)** - Learn how active learning works
3. **[[Read the Labeling Workflow](https://github.com/sairam-s0/LabelOps/wiki/Labeling-Workflow)](https://github.com/sairam-s0/LabelOps/wiki/Labeling-Workflow)** - Step-by-step usage guide

---

## Configuration (Optional)

### Customize Entropy Threshold

The default threshold is 0.6. To change it, edit `src/core/entropy.py`:

```python
# Line ~20
ENTROPY_THRESHOLD = 0.6  # Change to 0.5 for more manual labels, 0.7 for fewer
```

### Adjust Training Frequency

Default is 30 samples. To change it, edit `src/core/training_orchestrator.py`:

```python
# Line ~30
TRAINING_QUEUE_THRESHOLD = 30  # Change to 20 for more frequent training
```

---

## Updating LabelOps

To get the latest version:

```bash
cd LabelOps
git pull origin main
pip install -r requirements.txt --upgrade
```

---

## Uninstalling

To remove LabelOps:

```bash
# Deactivate virtual environment
deactivate

# Remove the directory
cd ..
rm -rf LabelOps
```

---

## Getting Help

- **Installation issues?** → Check [[Troubleshooting & FAQ](https://github.com/sairam-s0/LabelOps/wiki/Troubleshooting-and-FAQ)](https://github.com/sairam-s0/LabelOps/wiki/Troubleshooting-and-FAQ)
- **Want to contribute?** → See Development Environment Setup
- **Found a bug?** → [[Report it on GitHub](https://github.com/sairam-s0/LabelOps/issues)](https://github.com/sairam-s0/LabelOps/issues)

---

*Ready to label? Proceed to the [[Quick Start Tutorial](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial)](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial)!*