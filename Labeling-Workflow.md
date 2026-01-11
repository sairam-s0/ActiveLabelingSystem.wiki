# Labeling Workflow

This page explains the complete labeling workflow in **ActiveLabelingSystem**, from loading images to training improved models and exporting final labels.

The workflow is designed to minimize manual effort by focusing human attention only where the model is uncertain.

---

## Table of Contents
- [Workflow Overview](#workflow-overview)
- [Step-by-Step Process](#step-by-step-process)
- [Auto-Accepted Detections](#auto-accepted-detections)
- [Manual Review and Correction](#manual-review-and-correction)
- [Drawing New Bounding Boxes](#drawing-new-bounding-boxes)
- [Class Management](#class-management)
- [Training Triggers](#training-triggers)
- [Best Practices](#best-practices)

- [Troubleshooting](#troubleshooting)

---

## Workflow Overview

```

Load Images
↓
Run Model Inference (YOLO)
↓
Compute Uncertainty (Entropy)
↓
Route Detections
├─ Low entropy → Auto-accept
└─ High entropy → Manual review
↓
Human corrections
↓
Save labels
↓
Training threshold reached?
├─ No → Continue labeling
└─ Yes → Train shadow model
↓
Promote improved model
↓
Continue with better model

```

---

## Step-by-Step Process

### Step 1: Load Images

**Action**
1. Click **Load Images** or press `Ctrl + O`
2. Select one or more images
3. Confirm selection

**What the system does**
- Loads images into memory
- Runs inference using the current model
- Computes entropy for each detection
- Prepares results for review

Status messages appear in the bottom bar as processing continues.

---

### Step 2: Review the Image

Each image is displayed with detected bounding boxes and metadata.

**Bounding box states**
- Green: auto-accepted (low uncertainty)
- Yellow: requires review (high uncertainty)
- Blue: manually labeled or corrected
- Red: deleted

Each detection shows:
- Predicted class
- Confidence score
- Entropy score

Navigation controls allow moving forward, backward, skipping, or entering manual mode.

---

## Auto-Accepted Detections

Auto-acceptance is applied when predictions meet quality criteria.

**Typical conditions**
```

Entropy < 0.6
Class confidence > 0.7
Bounding box alignment is reasonable

````

### What to Do

- If the detection is correct, move to the next image.
- If incorrect:
  - Right-click the box
  - Change the class or delete it
  - The detection becomes a manual label

### Recommended Validation

Even with auto-acceptance enabled:
- Review every 8–10 images
- Look for repeated misclassifications
- Correct systematic errors early

---

## Manual Review and Correction

Manual review is required for uncertain detections.

### Correcting Classes

1. Right-click the bounding box
2. Select the correct class from the dropdown
3. Confirm the selection

The box turns blue and is saved automatically.

---

### Adjusting Bounding Boxes

**Resize**
- Drag corner handles to refine box size

**Move**
- Drag the box to reposition

**Redraw**
- Delete the box
- Draw a new one in manual mode

Use redraw when the original box is poorly positioned.

---

### Handling Duplicate Detections

If multiple boxes overlap the same object:
- Keep the most accurate one
- Delete the rest
- Alternatively, redraw a single clean box

---

## Drawing New Bounding Boxes

Manual boxes are needed when:
- Objects are missed entirely
- Objects are partially visible
- New or rare classes appear

### How to Draw

1. Enter manual mode (`M`)
2. Click and drag to draw a box
3. Select a class
4. Confirm

The label is saved immediately.

### Box Quality Guidelines

- Include the entire object
- Avoid excessive background
- Leave a small margin (5–10%)
- Keep boxes tight and consistent

---

## Class Management

### Viewing Classes

- Press `C` in the GUI
- Or inspect `class_mapping.yaml`

Example:
```yaml
classes:
  0: dog
  1: cat
  2: person
  3: car
````

---

### Adding New Classes

**During labeling**

* Select “Add New Class” from the dropdown
* Enter the class name

**Manually**

* Edit `class_mapping.yaml`
* Assign the next available index

---

### Renaming or Deleting Classes

* Avoid renaming mid-project
* Deleting is safe only if no labels exist
* Always back up `labels.json` first

---

## Training Triggers

### Automatic Training

Training starts when enough manual labels are collected.

```
Manual labels ≥ 30 → Start training
```

A progress bar shows how close the system is to training.

---

### Manual Training

Training can be triggered manually:

* Menu → Tools → Force Training
* Or `Ctrl + T`

This is useful for testing but may not improve results with few samples.

---

### Training Process

Training runs in the background:

* Uses new labels plus replay samples
* Evaluates performance
* Promotes the model only if it improves

You can continue labeling during training.

After completion:

* `active_model.pt` updates automatically
* Previous models are archived

---

## Best Practices

### Label Quality

* Be consistent with class definitions
* Prioritize correctness over speed
* Avoid guessing—skip if unsure

### Efficiency

* Label in focused batches
* Group similar images
* Take breaks to avoid fatigue

### Avoid These Mistakes

* Blindly trusting auto-accepts
* Inconsistent class naming
* Labeling partially visible objects incorrectly
* Skipping validation entirely

---

## Troubleshooting

| Issue                   | Resolution                         |
| ----------------------- | ---------------------------------- |
| Cannot draw boxes       | Enable manual mode (`M`)           |
| Class cannot be changed | Right-click the box                |
| Training not starting   | Only manual labels count           |
| Model not improving     | Check label diversity              |
| Many manual reviews     | Expected early; improves over time |

For additional help, see
[[Troubleshooting & FAQ]](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Troubleshooting-&-FAQ)

---

## Next Steps

* [[Core Concepts]](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Core-Concepts)
* [[Quick Start Tutorial]](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Quick-Start-Tutorial)


---

This workflow is designed to reduce manual labeling effort while maintaining dataset quality. With consistent use, the amount of human review required decreases significantly over time.



---
