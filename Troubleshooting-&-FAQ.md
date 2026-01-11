# Troubleshooting & FAQ

This page addresses common issues, questions, and solutions when using ActiveLabelingSystem.

---

**Jump to section:**

**Troubleshooting:**
- [Installation Issues](#installation-issues)
- [GUI Problems](#gui-problems)  
- [Training Failures](#training-failures)
- [Performance Issues](#performance-issues)
- [Data & Labels](#data--labels)

**FAQ:**
- [General Questions](#general-questions)
- [Active Learning Questions](#active-learning-questions)
- [Model & Training Questions](#model--training-questions)
- [Workflow & Best Practices](#workflow--best-practices)

---

## Installation Issues

### 🧪 Quick Diagnosis: Run the Test Suite

**Before troubleshooting manually, run the automated test suite:**

```bash
# Linux/Mac
./run_tests.sh

# Windows
run_tests.bat

# Or directly
python test_system.py
```

The test suite will:
- ✅ Identify exactly what's broken
- ✅ Test all 26 components systematically
- ✅ Generate detailed `test_report.json`
- ✅ Give you a clear grade (A/B/C/F)

**Interpreting Results:**
- **Grade A/B**: System is working! Minor issues at most
- **Grade C**: Functional but with limitations
- **Grade F**: Critical failures - see specific failed tests

**If tests fail, check `test_report.json` for detailed error messages.**

---

### ❌ `ModuleNotFoundError: No module named 'PyQt6'`

**Symptoms:**
```bash
$ python main.py
ModuleNotFoundError: No module named 'PyQt6'
```

**Causes:**
- PyQt6 not installed
- Wrong virtual environment activated
- System Python vs venv Python mismatch

**Solutions:**

```bash
# 1. Ensure virtual environment is activated
source venv/bin/activate  # Linux/macOS
# or: venv\Scripts\activate  # Windows

# 2. Install PyQt6
pip install PyQt6

# 3. Verify installation
python -c "import PyQt6; print('OK')"
```

**If still failing:**
```bash
# Try upgrading pip first
pip install --upgrade pip

# Reinstall PyQt6
pip uninstall PyQt6
pip install PyQt6
```

---

### ❌ `CUDA out of memory`

**Symptoms:**
```
RuntimeError: CUDA out of memory. Tried to allocate 2.00 GiB
```

**Causes:**
- GPU has insufficient VRAM
- Other processes using GPU
- Batch size too large

**Solutions:**

**Option 1: Use CPU mode**
```bash
# Set environment variable before running
export CUDA_VISIBLE_DEVICES=""  # Linux/macOS
set CUDA_VISIBLE_DEVICES=  # Windows

python main.py
```

**Option 2: Free up GPU memory**
```bash
# Check GPU usage
nvidia-smi

# Kill other GPU processes if possible
# Then restart ActiveLabelingSystem
```

**Option 3: Reduce image size**
```python
# In src/core/inference.py
# Change image size parameter
imgsz=640  # Default
# Change to:
imgsz=320  # Half size, uses ~75% less memory
```

---

### ❌ `Ray initialization failed`

**Symptoms:**
```
Failed to initialize Ray: Address already in use
```

**Quick Fix:**
```bash
# Stop any existing Ray processes
ray stop

# Or kill stuck processes
pkill -9 ray

# Run test suite to verify
python test_system.py
```

**What the Test Suite Shows:**
```
Testing: Ray CPU Mode... ✓ PASS
Testing: Ray GPU Mode... ✓ PASS (if GPU available)
```

If Ray tests fail, check the detailed error in `test_report.json`.

**Permanent fix:**
```bash
# Add to main.py startup
import ray
ray.shutdown()  # Clean shutdown any existing session
ray.init()
```

---

### ❌ `Permission denied` when creating symlink (Windows)

**Symptoms:**
```
OSError: [WinError 1314] A required privilege is not held
```

**Cause:**
- Windows requires admin rights for symlinks (pre-Win10 1703)

**Solutions:**

**Option 1: Enable Developer Mode** (Windows 10+)
1. Settings → Update & Security → For Developers
2. Enable "Developer Mode"
3. Restart ActiveLabelingSystem

**Option 2: Run as Administrator**
1. Right-click `main.py`
2. "Run as Administrator"

**Option 3: Use file copy instead of symlink**
```python
# Edit src/core/model_manager.py
# Replace symlink with copy
import shutil
shutil.copy(shadow_model_path, 'active_model.pt')
```

---

## GUI Problems

### ❌ GUI doesn't open / Black screen

**Symptoms:**
- Window opens but stays black
- No error messages
- Application appears to hang

**Causes:**
- PyQt6 version incompatibility
- Display server issues (Linux)
- Missing OpenGL libraries

**Solutions:**

**Check PyQt6 version:**
```bash
pip show PyQt6
# Should be >= 6.4.0

# If older:
pip install --upgrade PyQt6

# Verify with test suite
python test_system.py
# Look for: "Testing: PyQt6 GUI framework... ✓ PASS"
```

**Linux-specific (X11/Wayland):**
```bash
# Try forcing X11
export QT_QPA_PLATFORM=xcb
python main.py

# Or Wayland
export QT_QPA_PLATFORM=wayland
python main.py
```

**Install missing dependencies (Linux):**
```bash
# Ubuntu/Debian
sudo apt install libxcb-xinerama0 libxcb-cursor0

# Fedora
sudo dnf install qt6-qtwayland
```

---

### ❌ Images not displaying correctly

**Symptoms:**
- Images appear distorted
- Wrong colors
- Rotated/flipped incorrectly

**Causes:**
- OpenCV color channel order (BGR vs RGB)
- Image metadata (EXIF orientation)

**Solutions:**

**Check OpenCV installation:**
```bash
python -c "import cv2; print(cv2.__version__)"
# Should be >= 4.7.0
```

**Fix color channels (if needed):**
```python
# In src/core/inference.py
# After loading image
image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
```

**Handle EXIF orientation:**
```bash
# Install Pillow with EXIF support
pip install Pillow

# Images will auto-rotate based on EXIF
```

---

### ❌ Bounding boxes not visible

**Symptoms:**
- Predictions run but boxes don't appear
- Console shows detections but GUI is empty

**Causes:**
- Box color matching background
- Rendering order issue
- Coordinate system mismatch

**Solutions:**

**Check box colors:**
```python
# In main.py, modify box colors
green_box = QColor(0, 255, 0, 150)  # More opaque
yellow_box = QColor(255, 255, 0, 200)
```

**Verify coordinates:**
```python
# Print detection coordinates
print(f"Box: {bbox}, Image size: {image.shape}")
# Ensure bbox is within image bounds
```

---

## Training Failures

### ❌ Training doesn't start

**Symptoms:**
- Labeled 30+ images but training never triggers
- Training queue stuck at 29/30

**Causes:**
- **Auto-accepted labels don't count toward training**
- Manual label count miscounted
- Training orchestrator not running

**Solutions:**

**Check manual label count:**
```bash
# Count manual labels (not auto-accepted)
grep '"auto_accepted": false' labels.json | wc -l
```

**Force training:**
```python
# In GUI: Menu → Tools → Force Training
# Or add to code:
from src.core.training_orchestrator import TrainingOrchestrator
orchestrator.trigger_training(force=True)
```

**Verify orchestrator is running:**
```python
# Check Ray status
import ray
ray.is_initialized()  # Should return True
```

---

### ❌ Training runs but model doesn't improve

**Symptoms:**
- Training completes successfully
- Validation mAP doesn't increase
- More manual reviews needed after training

**Causes:**
- Insufficient label variety
- Low-quality labels
- Overfitting to training set
- Wrong hyperparameters

**Solutions:**

**Check label variety:**
```bash
# Count labels per class
grep -o '"class": "[^"]*"' labels.json | sort | uniq -c

# Should have at least 5-10 samples per class
```

**Improve label quality:**
- ✅ Tight bounding boxes (minimal background)
- ✅ Complete objects (not truncated)
- ✅ Consistent class naming
- ✅ Diverse scenes and angles

**Adjust hyperparameters:**
```python
# In src/core/shadow_trainer.py
# Increase epochs for more learning
epochs=100  # Default: 50

# Decrease learning rate for stability
lr0=0.0005  # Default: 0.001

# Unfreeze more layers
freeze=[0, 1, 2, 3, 4]  # Default: [0-9]
```

---

### ❌ `Training crashed: Out of memory`

**Symptoms:**
```
Killed
or
RuntimeError: CUDA out of memory
```

**Causes:**
- Batch size too large
- Image resolution too high
- Insufficient RAM/VRAM

**Solutions:**

**Reduce batch size:**
```python
# In src/core/shadow_trainer.py
batch_size=8  # Default: 16
# Or even smaller:
batch_size=4
```

**Reduce image size:**
```python
# In training config
imgsz=320  # Default: 640
```

**Use CPU training (slower but works):**
```python
device='cpu'  # Instead of 'cuda'
```

---

### ❌ Model promotion fails

**Symptoms:**
```
[Error] Failed to promote shadow model
Validation mAP: 0.65 (Current: 0.68)
```

**Cause:**
- New model performs worse than current

**This is normal!** It means:
- Quality gate is working
- Current model is better
- Need more/better training data

**Solutions:**

**Collect more labels:**
- Label another 30-50 images
- Focus on diverse examples
- Include edge cases

**Lower promotion threshold** (if acceptable):
```python
# In src/core/model_manager.py
# Allow promotion if within 5% of current
if new_map > current_map * 0.95:  # Instead of new_map > current_map
    promote()
```

---

## Performance Issues

### 🐌 Inference is very slow

**Symptoms:**
- Each image takes 5-10 seconds
- GUI feels laggy

**Causes:**
- Running on CPU instead of GPU
- Large images
- Model not optimized

**Solutions:**

**Verify GPU is being used:**
```python
import torch
print(f"CUDA available: {torch.cuda.is_available()}")
print(f"Current device: {torch.cuda.current_device()}")
```

**If CPU-only:**
```bash
# Install CUDA-enabled PyTorch
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
```

**Resize large images:**
```python
# In inference pipeline
max_size = 1280
if image.shape[0] > max_size or image.shape[1] > max_size:
    image = cv2.resize(image, (max_size, max_size))
```

**Use smaller YOLO model:**
```python
# In model_manager.py
model_name = 'yolov8n.pt'  # Fastest (current)
# Already using the smallest!

# Or switch to quantized model (if available)
model_name = 'yolov8n-int8.pt'
```

---

### 🐌 Training takes too long

**Symptoms:**
- Training > 30 minutes on GPU
- Training > 2 hours on CPU

**Causes:**
- Too many epochs
- Large images
- CPU-only mode

**Solutions:**

**Reduce epochs:**
```python
# In shadow_trainer.py
epochs=30  # Instead of 50
```

**Use GPU if available:**
```bash
# Check GPU
nvidia-smi

# Ensure PyTorch sees it
python -c "import torch; print(torch.cuda.is_available())"
```

**Reduce image size during training:**
```python
# In training config
imgsz=320  # Faster training
```

---

### 💾 High memory usage

**Symptoms:**
- System slows down
- Swap usage increases
- Out of memory errors

**Causes:**
- Too many images loaded in memory
- Memory leak
- Large model

**Solutions:**

**Lazy image loading:**
```python
# Don't load all images at once
# Load on-demand when viewing
```

**Clear cache periodically:**
```python
import gc
gc.collect()  # Force garbage collection
```

**Monitor memory:**
```bash
# Linux
watch -n 1 free -h

# Or use htop
htop
```

---

## Data & Labels

### ❌ `labels.json` corrupted

**Symptoms:**
```
JSONDecodeError: Expecting ',' delimiter
```

**Causes:**
- Interrupted write operation
- Manual editing error
- Disk full

**Solutions:**

**Restore from backup:**
```bash
# ActiveLabelingSystem auto-creates backups
cp labels.json.backup labels.json
```

**Fix manually:**
```bash
# Validate JSON syntax
python -m json.tool labels.json

# Shows where the error is
```

**Start fresh (last resort):**
```bash
# Rename corrupted file
mv labels.json labels.json.corrupted

# ActiveLabelingSystem will create new one
# Previous labels are lost!
```

---

### ❌ Class names inconsistent

**Symptoms:**
- Same object labeled as "dog", "Dog", "DOG"
- Training fails due to unknown classes

**Cause:**
- Case-sensitive naming
- Typos during labeling

**Solutions:**

**Standardize class names:**
```bash
# Edit labels.json
# Replace all variations with standard name

sed -i 's/"Dog"/"dog"/g' labels.json
sed -i 's/"DOG"/"dog"/g' labels.json
```

**Update class_mapping.yaml:**
```yaml
classes:
  0: dog  # Standardized
  1: cat
  2: person
```

**Prevent future issues:**
- Use dropdown (not free-text)
- Define classes beforehand
- Use lowercase consistently

---

### ❌ Can't find labeled images

**Symptoms:**
- Labels exist in `labels.json`
- But corresponding images missing

**Causes:**
- Images moved/deleted
- Path changed
- Filename mismatch

**Solutions:**

**Check image paths:**
```bash
# List files referenced in labels.json
grep -o '"[^"]*\.jpg"' labels.json | sort -u

# Compare with actual files
ls data/your_dataset/
```

**Update paths if moved:**
```python
# Python script to fix paths
import json

with open('labels.json') as f:
    labels = json.load(f)

# Update paths
new_labels = {}
for old_path, boxes in labels.items():
    new_path = old_path.replace('old/path/', 'new/path/')
    new_labels[new_path] = boxes

with open('labels.json', 'w') as f:
    json.dump(new_labels, f, indent=2)
```

---

## General Questions

### ❓ What's the difference between auto-accepted and manual labels?

**Auto-accepted:**
- Model is confident (entropy < 0.6)
- Automatically saved to `labels.json`
- **Don't count toward training trigger**
- Still validated by user (should spot-check)

**Manual labels:**
- Model is uncertain (entropy ≥ 0.6) OR user-drawn
- Require human decision
- **Count toward 30-sample training trigger**
- Highest quality for model improvement

**Why the distinction?**
- Training needs new information
- Auto-accepted labels don't teach the model anything new
- Manual labels resolve model's confusion → drive improvement

---

### ❓ How accurate is ActiveLabelingSystem?

**Depends on:**
1. **Base model quality**: YOLOv8 is state-of-the-art
2. **Your labels**: Quality in = quality out
3. **Training cycles**: Improves over time
4. **Dataset**: Some domains easier than others

**Typical accuracy:**
- **After cycle 1**: 70-80% (some errors)
- **After cycle 3**: 85-90% (few errors)
- **After cycle 5+**: 90-95% (rare errors)

**Always validate:**
- Spot-check auto-accepted labels
- Review before final export
- Use in production with human oversight

---

### ❓ Can I use ActiveLabelingSystem for segmentation?

**Current version: No**
- ActiveLabelingSystem only supports **bounding boxes** (object detection)
- Does not support pixel-level masks (segmentation)

**Workaround:**
- Use ActiveLabelingSystem for initial bounding boxes
- Export boxes
- Use other tool (LabelMe, CVAT) for refinement to masks

**Future:**
- Segmentation support is on the roadmap
- Would use YOLOv8-seg models

---

### ❓ Is my data sent to the cloud?

**No! Absolutely not.**

ActiveLabelingSystem is **100% local-first:**
- ✅ All processing on your machine
- ✅ No internet required (after install)
- ✅ No telemetry or analytics
- ✅ No external API calls
- ✅ Your data never leaves your disk

**Privacy guarantee:**
- Open source - verify yourself
- No "phone home" functionality
- Works offline

---

## Active Learning Questions

### ❓ Why does entropy threshold = 0.6?

**Short answer:** Empirically determined through experiments.

**Long answer:**
- 0.6 balances precision vs. recall
- Lower (0.5): More manual reviews, fewer errors
- Higher (0.7): Fewer manual reviews, more errors possible

**Tuning for your needs:**
```python
# In src/core/entropy.py
ENTROPY_THRESHOLD = 0.6

# Adjust based on:
# - Your tolerance for errors
# - Amount of time available
# - Dataset difficulty
```

**Recommendations:**
- **High-stakes** (medical, legal): Use 0.5
- **Standard use**: Keep at 0.6
- **Quick labeling**: Try 0.7

---

### ❓ How many images do I need minimum?

**For active learning to work:**
- **Absolute minimum**: 100 images
- **Recommended**: 500-1,000+ images

**Why:**
- Need diversity for model to learn patterns
- Need enough uncertain samples to trigger training
- Too few images → no efficiency gains

**Rule of thumb:**
```
< 100 images:     Just label manually
100-500 images:   Some benefit from active learning
500-5,000:        Sweet spot for active learning
5,000+:           Maximum efficiency gains
```

---

### ❓ Can I change the training frequency?

**Yes!**

**Default:** Train every 30 manual labels

**To change:**
```python
# In src/core/training_orchestrator.py
TRAINING_QUEUE_THRESHOLD = 30

# Examples:
TRAINING_QUEUE_THRESHOLD = 20  # More frequent (faster cycles)
TRAINING_QUEUE_THRESHOLD = 50  # Less frequent (slower but more data)
```

**Trade-offs:**
- **Smaller (20)**: Faster feedback, more training runs
- **Larger (50)**: More data per cycle, better improvements

**Recommendation:** Keep at 30 for most use cases

---

## Model & Training Questions

### ❓ Can I use my own pre-trained model?

**Yes!**

**Steps:**
1. Convert your model to YOLOv8 format
2. Place in `models/` directory
3. Update model path in code:

```python
# In src/core/model_manager.py
base_model = 'path/to/your/model.pt'
```

**Requirements:**
- Must be YOLO-compatible
- Same input/output format
- Classes must match your dataset

---

### ❓ How do I rollback to a previous model?

**Manual rollback:**
```bash
# List available versions
ls -l models/versions/

# Update symlink to previous version
ln -sf versions/shadow_v1736524800.pt models/active_model.pt
```

**Or in GUI:**
1. Menu → Tools → Model Management
2. Select previous version
3. Click "Activate"

**Model is immediately in use!**

---

### ❓ What's the difference between shadow and active model?

**Active Model:**
- Currently used for predictions
- Pointed to by `active_model.pt` symlink
- Production model

**Shadow Model:**
- Training in background
- Not yet promoted
- Candidate model

**Flow:**
```
Shadow trains → Validates → If better → Promoted to Active
                         → If worse → Discarded
```

---

## Workflow & Best Practices

### ❓ Should I label in batches or all at once?

**Recommended: Batches**

**Optimal workflow:**
1. Label 30-50 images
2. Let training complete
3. Label next 30-50 with improved model
4. Repeat

**Why batches are better:**
- See immediate improvement
- Less fatigue
- Easier to maintain quality
- Can adjust strategy based on results

**Avoid:**
- Labeling 1,000+ images before first training
- You're doing work the model could auto-accept!

---

### ❓ How long should labeling take?

**Per image:**
- Auto-accepted: 2-5 seconds (just verify)
- Manual review: 30-60 seconds
- Complex scenes: 1-3 minutes

**For full dataset:**
```
Traditional (1,000 images, all manual):
  1,000 × 60 sec = 16.7 hours

Active Learning (1,000 images, 30% manual):
  300 × 60 sec + 700 × 5 sec = 6 hours

Savings: ~65% time
```

---

### ❓ What if I make a mistake?

**During labeling:**
- Press `Ctrl+Z` to undo last action
- Go back to previous image with `←` button
- Right-click box to change class

**After saving:**
- Edit `labels.json` manually (advanced)
- Re-label the image (override previous)
- Next training will use corrected label

**Best practice:**
- Spot-check your work every 10-20 images
- Fix mistakes immediately
- Don't worry—small errors won't break training

---

### ❓ When should I export labels?

**Export when:**
- ✅ Labeled entire dataset
- ✅ Model performance plateaued
- ✅ Spot-checked and validated quality
- ✅ Ready for final training or production

**Don't export:**
- ❌ Mid-labeling (you'll have to re-export)
- ❌ Before validating quality
- ❌ If planning more training cycles

**Export format:**
```bash
# Export to YOLO format
python export_labels.py --format yolo --output ./final_labels/

# Or COCO format
python export_labels.py --format coco --output ./final_labels/
```

---

## Still Having Issues?

### Automated Diagnosis

**Always run the test suite first:**
```bash
python test_system.py
```

This generates `test_report.json` with detailed diagnostics.

### Getting Help

**When reporting issues, include:**

1. **Test report**: Share `test_report.json`
2. **Your grade**: A/B/C/F from test suite
3. **System info**:
   ```bash
   python --version
   python -c "import torch; print(torch.__version__)"
   python -c "import torch; print(torch.cuda.is_available())"
   ```
4. **Specific error messages** from failed tests

### Testing on Another Computer

**Instructions for testing ActiveLabelingSystem on a friend's/colleague's computer:**

1. Copy project folder to their computer
2. Have them run: `./run_tests.sh` or `run_tests.bat`
3. They report back:
   - ✅ Grade (A/B/C/F)
   - ✅ GPU detected or not
   - ✅ Any failed test names

**What grades mean:**
- **A (90-100%)**: Perfect, all features working
- **B (75-89%)**: Good, works without GPU (training slower but fine)
- **C (60-74%)**: Functional with limitations
- **F (<60%)**: Critical issues - needs debugging

### Support Channels

1. **Check logs:**
   ```bash
   # Run with verbose output
   python main.py --verbose
   ```

2. **Search GitHub issues:**
   - [[github.com/sairam-s0/ActiveLabelingSystem/issues](https://github.com/sairam-s0/ActiveLabelingSystem/issues)](https://github.com/sairam-s0/ActiveLabelingSystem/issues)

3. **Report a bug:**
   - Include: OS, Python version, error message, steps to reproduce
   - [[Create new issue](https://github.com/sairam-s0/ActiveLabelingSystem/issues/new)](https://github.com/sairam-s0/ActiveLabelingSystem/issues/new)

4. **Community support:**
   - GitHub Discussions
   - Stack Overflow (tag: `ActiveLabelingSystem`)

---

## Related Documentation

- **[[Getting Started](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Getting-Started)](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Getting-Started)** - Installation guide
- **[[Quick Start Tutorial](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Quick-Start-Tutorial)](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Quick-Start-Tutorial)** - Hands-on walkthrough
- **[[Core Concepts](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Core-Concepts)](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Core-Concepts)** - Understand the theory
- **[[Labeling Workflow](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Labeling-Workflow)](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Labeling-Workflow)** - Detailed usage guide
- **[[System Architecture](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/System-Architecture)](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/System-Architecture)** - How it works

---

*Most issues have simple solutions! Don't hesitate to ask for help if stuck.* 🚀