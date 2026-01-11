<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Quick Start Tutorial</h1>
<p>This 10-minute tutorial will walk you through a complete labeling session with ActiveLabelingSystem, from loading images to seeing your first model improvement.</p>
<h2>What You'll Learn</h2>
<ul>
<li>✅ How to load and review images</li>
<li>✅ Understanding entropy scores and auto-acceptance</li>
<li>✅ Manual labeling workflow</li>
<li>✅ Triggering automatic training</li>
<li>✅ Seeing model improvement in action</li>
</ul>
<p><strong>Time Required</strong>: 10-15 minutes<br>
<strong>Prerequisites</strong>: <a href="https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Getting-Started">Installation complete</a></p>
<hr>
<h2>Step 1: Prepare Sample Data (2 minutes)</h2>
<h3>Download Sample Images</h3>
<p>For this tutorial, you'll need some images to label. You can:</p>
<p><strong>Option A: Use your own images</strong></p>
<pre><code class="language-bash"># Create a data directory
mkdir -p data/tutorial_images

# Copy your images there
cp /path/to/your/images/*.jpg data/tutorial_images/
</code></pre>
<p><strong>Option B: Download sample dataset</strong></p>
<pre><code class="language-bash"># Create directory
mkdir -p data/tutorial_images

# Download sample images (example: COCO validation set)
# Or use any object detection dataset you have
</code></pre>
<p><strong>Requirements</strong>:</p>
<ul>
<li>At least 50-100 images</li>
<li>Common formats: <code>.jpg</code>, <code>.png</code>, <code>.jpeg</code></li>
<li>Images should contain objects you want to detect</li>
</ul>
<h3>Expected Directory Structure</h3>
<pre><code>ActiveLabelingSystem/
└── data/
    └── tutorial_images/
        ├── image_001.jpg
        ├── image_002.jpg
        ├── ...
        └── image_100.jpg
</code></pre>
<hr>
<h2>Step 2: Launch ActiveLabelingSystem (1 minute)</h2>
<pre><code class="language-bash"># Make sure you're in the ActiveLabelingSystem directory
cd ActiveLabelingSystem

# Activate virtual environment
source venv/bin/activate  # Linux/macOS
# or: venv\Scripts\activate  # Windows

# Launch the application
python main.py
</code></pre>
<p>You should see the ActiveLabelingSystem GUI window open with:</p>
<ul>
<li>Title: "ActiveLabelingSystem v2.3"</li>
<li>"Load Images" button</li>
<li>Empty canvas area</li>
</ul>
<hr>
<h2>Step 3: Load Your Images (1 minute)</h2>
<ol>
<li><strong>Click "Load Images"</strong> button</li>
<li><strong>Navigate</strong> to <code>data/tutorial_images/</code></li>
<li><strong>Select all images</strong> (Ctrl+A / Cmd+A)</li>
<li><strong>Click "Open"</strong></li>
</ol>
<p><strong>What happens now:</strong></p>
<ul>
<li>Images are loaded into the system</li>
<li>Base YOLO model runs inference on the first image</li>
<li>Entropy scores are calculated</li>
<li>Results appear in the GUI</li>
</ul>
<h3>Understanding the Display</h3>
<p>After loading, you'll see:</p>
<pre><code>┌─────────────────────────────────────────┐
│  Image: image_001.jpg                   │
│  ┌───────────────────────────────────┐  │
│  │                                   │  │
│  │   [Image with bounding boxes]     │  │
│  │                                   │  │
│  │   Green boxes = High confidence   │  │
│  │   Yellow boxes = Needs review     │  │
│  │                                   │  │
│  └───────────────────────────────────┘  │
│                                          │
│  Entropy: 0.15 ✅ (Auto-accepted)       │
│  or                                      │
│  Entropy: 0.72 ⚠️ (Needs manual review) │
│                                          │
│  [&lt; Previous] [Next &gt;] [Skip]           │
└─────────────────────────────────────────┘
</code></pre>
<hr>
<h2>Step 4: Review Auto-Accepted Detections (2 minutes)</h2>
<h3>High Confidence Detections (Entropy &lt; 0.6)</h3>
<p>When you see <strong>green boxes</strong> with low entropy scores:</p>
<p><strong>Example Display:</strong></p>
<pre><code>Detection: "car" 
Confidence: 0.95
Entropy: 0.15 ✅
Status: Auto-accepted
</code></pre>
<p><strong>What this means:</strong></p>
<ul>
<li>Model is very confident (95% sure it's a car)</li>
<li>Entropy is low (0.15 &lt;&lt; 0.6 threshold)</li>
<li><strong>No action needed</strong> - automatically saved</li>
<li>Click "Next &gt;" to move to next image</li>
</ul>
<p><strong>Your job</strong>: Just verify it looks correct and move on!</p>
<h3>Practice</h3>
<ol>
<li>Click through 5-10 auto-accepted images</li>
<li>Notice how the system shows entropy scores</li>
<li>See that green boxes are already labeled</li>
</ol>
<hr>
<h2>Step 5: Manual Labeling (3 minutes)</h2>
<h3>Low Confidence Detections (Entropy ≥ 0.6)</h3>
<p>When you see <strong>yellow/orange boxes</strong> with high entropy:</p>
<p><strong>Example Display:</strong></p>
<pre><code>Detection: Unknown
Probabilities: [dog: 0.35, cat: 0.33, fox: 0.32]
Entropy: 0.98 ⚠️
Status: Requires manual review
</code></pre>
<p><strong>What this means:</strong></p>
<ul>
<li>Model is confused (probabilities are similar)</li>
<li>Entropy is high (0.98 &gt;&gt; 0.6 threshold)</li>
<li><strong>Manual labeling required</strong></li>
</ul>
<h3>How to Label</h3>
<ol>
<li><strong>Right-click</strong> on the bounding box</li>
<li><strong>Select correct class</strong> from dropdown:
<pre><code>┌─────────────┐│ &gt; dog       ││   cat       ││   person    ││   car       ││   bike      │└─────────────┘
</code></pre></li>
<li><strong>Click to confirm</strong></li>
<li>Box turns <strong>blue</strong> (manually labeled)</li>
<li>Click "Next &gt;" to continue</li>
</ol>
<h3>Adding New Boxes</h3>
<p>If the model missed an object:</p>
<ol>
<li><strong>Click "Manual Label" button</strong></li>
<li><strong>Draw a box</strong> by clicking and dragging</li>
<li><strong>Select class</strong> from dropdown</li>
<li><strong>Confirm</strong> - box is saved</li>
</ol>
<h3>Deleting Wrong Boxes</h3>
<p>If the model detected something that doesn't exist:</p>
<ol>
<li><strong>Right-click</strong> on the box</li>
<li><strong>Select "Delete"</strong></li>
<li>Box is removed</li>
</ol>
<h3>Practice</h3>
<ol>
<li>Label 10-15 uncertain images</li>
<li>Try adding a new box</li>
<li>Try deleting a wrong detection</li>
</ol>
<hr>
<h2>Step 6: Trigger Training (1 minute)</h2>
<h3>The 30-Sample Threshold</h3>
<p>ActiveLabelingSystem automatically trains a new model after <strong>30 manually labeled samples</strong>.</p>
<p><strong>Watch the bottom status bar:</strong></p>
<pre><code>Training Queue: 28/30 samples
</code></pre>
<p>After you label 2 more images:</p>
<pre><code>Training Queue: 30/30 samples ✓
Starting shadow training...
</code></pre>
<h3>What Happens During Training</h3>
<ol>
<li>
<p><strong>Background process starts</strong> (using Ray)</p>
</li>
<li>
<p><strong>Status updates</strong> appear:</p>
<pre><code>Training in progress... (Epoch 1/50)
Training in progress... (Epoch 25/50)
Training in progress... (Epoch 50/50)
Evaluating shadow model...
Promoting shadow model to active model...
Training complete! ✓
</code></pre>
</li>
<li>
<p><strong>You can keep labeling</strong> while training happens</p>
</li>
</ol>
<p><strong>Time</strong>: 5-10 minutes (GPU) or 20-30 minutes (CPU)</p>
<h3>Training Details</h3>
<p>The training process:</p>
<ul>
<li>Uses your <strong>30 new labels</strong> + <strong>10 replay buffer samples</strong></li>
<li>Trains for <strong>50 epochs</strong></li>
<li>Freezes backbone (prevents forgetting)</li>
<li>Validates on held-out data</li>
<li>Automatically promotes if quality improves</li>
</ul>
<hr>
<h2>Step 7: See Model Improvement (2 minutes)</h2>
<h3>After Training Completes</h3>
<p>Continue labeling the next batch of images. You should notice:</p>
<p><strong>Before training:</strong></p>
<pre><code>Images requiring manual review: ~40-50%
Entropy scores: Many &gt; 0.6
</code></pre>
<p><strong>After training:</strong></p>
<pre><code>Images requiring manual review: ~20-30%
Entropy scores: Fewer &gt; 0.6
More auto-accepted detections
</code></pre>
<h3>Example Comparison</h3>
<p><strong>Image #40 (Before Training):</strong></p>
<pre><code>Detection: Unknown
Entropy: 0.85 ⚠️
Action: Manual labeling required
</code></pre>
<p><strong>Image #70 (After Training):</strong></p>
<pre><code>Detection: "dog"
Confidence: 0.89
Entropy: 0.25 ✅
Action: Auto-accepted
</code></pre>
<h3>The Virtuous Cycle</h3>
<pre><code>More Labels → Better Model → Higher Confidence
     ↑                              ↓
     └──── Fewer Manual Reviews ────┘
</code></pre>
<p>Each training cycle:</p>
<ul>
<li>✅ Improves accuracy</li>
<li>✅ Reduces entropy on similar images</li>
<li>✅ Decreases manual labeling needed</li>
</ul>
<hr>
<h2>Step 8: Check Your Progress</h2>
<h3>View Statistics</h3>
<p>Check <code>labels.json</code> to see your labeled data:</p>
<pre><code class="language-bash">cat labels.json | python -m json.tool | head -20
</code></pre>
<p><strong>Expected output:</strong></p>
<pre><code class="language-json">{
  "image_001.jpg": [
    {
      "bbox": [100, 200, 300, 400],
      "class": "car",
      "confidence": 0.95,
      "entropy": 0.15,
      "auto_accepted": true
    }
  ],
  "image_015.jpg": [
    {
      "bbox": [50, 100, 250, 350],
      "class": "dog",
      "confidence": 0.72,
      "entropy": 0.68,
      "auto_accepted": false,
      "manual_label": true
    }
  ]
}
</code></pre>
<h3>Check Model Versions</h3>
<pre><code class="language-bash">ls -la models/versions/
</code></pre>
<p><strong>Output:</strong></p>
<pre><code>active_model.pt -&gt; versions/shadow_v1736524800.pt
versions/
  shadow_v1736524800.pt  (your first trained model)
  shadow_v1736528400.pt  (second model, if you continued)
</code></pre>
<hr>
<h2>Common Questions</h2>
<h3>Q: What if I make a labeling mistake?</h3>
<p><strong>A</strong>: You can go back and relabel:</p>
<ol>
<li>Use "&lt; Previous" to go back</li>
<li>Right-click the box</li>
<li>Select the correct class</li>
<li>The label is updated</li>
</ol>
<h3>Q: How do I know if training is working?</h3>
<p><strong>A</strong>: Watch for these signs:</p>
<ul>
<li>✅ More images auto-accepted over time</li>
<li>✅ Lower average entropy scores</li>
<li>✅ Fewer yellow boxes, more green boxes</li>
</ul>
<h3>Q: Can I change the entropy threshold?</h3>
<p><strong>A</strong>: Yes! Edit <code>src/core/entropy.py</code>:</p>
<pre><code class="language-python">ENTROPY_THRESHOLD = 0.6  # Lower = more manual, Higher = more auto
</code></pre>
<h3>Q: What if training fails?</h3>
<p><strong>A</strong>: Check the terminal output for errors. Common issues:</p>
<ul>
<li>Out of memory → Reduce batch size or use CPU</li>
<li>Ray initialization → Restart the application</li>
</ul>
<hr>
<h2>Next Steps</h2>
<p>🎉 <strong>Congratulations!</strong> You've completed your first labeling session with ActiveLabelingSystem!</p>
<h3>Continue Learning:</h3>
<ol>
<li><strong><a href="https://claude.ai/chat/Core-Concepts">Core Concepts</a></strong> - Understand the theory behind active learning</li>
<li><strong><a href="https://claude.ai/chat/Labeling-Workflow">Labeling Workflow</a></strong> - Advanced labeling techniques</li>
<li><strong><a href="https://claude.ai/chat/System-Architecture">System Architecture</a></strong> - How ActiveLabelingSystem works internally</li>
</ol>
<h3>Continue Labeling:</h3>
<ul>
<li>Keep going through your dataset</li>
<li>After each training cycle, note the improvement</li>
<li>Export final labels when done (see Exporting Labels)</li>
</ul>
<h3>Best Practices:</h3>
<ul>
<li>✅ Label in batches of 30-50 at a time</li>
<li>✅ Take breaks between training cycles</li>
<li>✅ Verify auto-accepted labels periodically</li>
<li>✅ Keep high-quality standards for manual labels</li>
</ul>
<hr>
<h2>Troubleshooting This Tutorial</h2>

Issue | Solution
-- | --
No images appear | Check image format (jpg, png) and path
All images need manual review | Expected for first batch - model will improve
Training never triggers | Need 30 manual labels (auto-accepted don't count)
Training takes too long | Normal on CPU (20-30 min), use GPU if available
Model not improving | Check label quality and variety


<p>For more help, see <a href="https://claude.ai/chat/Troubleshooting-and-FAQ">Troubleshooting &amp; FAQ</a>.</p>
<hr>
<p><em>Tutorial complete! You're now ready to use ActiveLabelingSystem on real projects!</em> 🚀</p></body></html><!--EndFragment-->
</body>
</html># Quick Start Tutorial

This 10-minute tutorial will walk you through a complete labeling session with ActiveLabelingSystem, from loading images to seeing your first model improvement.

## What You'll Learn

- ✅ How to load and review images
- ✅ Understanding entropy scores and auto-acceptance
- ✅ Manual labeling workflow
- ✅ Triggering automatic training
- ✅ Seeing model improvement in action

**Time Required**: 10-15 minutes  
**Prerequisites**: [[Installation complete](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Getting-Started)](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Getting-Started)

---

## Step 1: Prepare Sample Data (2 minutes)

### Download Sample Images

For this tutorial, you'll need some images to label. You can:

**Option A: Use your own images**
```bash
# Create a data directory
mkdir -p data/tutorial_images

# Copy your images there
cp /path/to/your/images/*.jpg data/tutorial_images/
```

**Option B: Download sample dataset**
```bash
# Create directory
mkdir -p data/tutorial_images

# Download sample images (example: COCO validation set)
# Or use any object detection dataset you have
```

**Requirements**:
- At least 50-100 images
- Common formats: `.jpg`, `.png`, `.jpeg`
- Images should contain objects you want to detect

### Expected Directory Structure

```
ActiveLabelingSystem/
└── data/
    └── tutorial_images/
        ├── image_001.jpg
        ├── image_002.jpg
        ├── ...
        └── image_100.jpg
```

---

## Step 2: Launch ActiveLabelingSystem (1 minute)

```bash
# Make sure you're in the ActiveLabelingSystem directory
cd ActiveLabelingSystem

# Activate virtual environment
source venv/bin/activate  # Linux/macOS
# or: venv\Scripts\activate  # Windows

# Launch the application
python main.py
```

You should see the ActiveLabelingSystem GUI window open with:
- Title: "ActiveLabelingSystem v2.3"
- "Load Images" button
- Empty canvas area

---

## Step 3: Load Your Images (1 minute)

1. **Click "Load Images"** button
2. **Navigate** to `data/tutorial_images/`
3. **Select all images** (Ctrl+A / Cmd+A)
4. **Click "Open"**

**What happens now:**
- Images are loaded into the system
- Base YOLO model runs inference on the first image
- Entropy scores are calculated
- Results appear in the GUI

### Understanding the Display

After loading, you'll see:

```
┌─────────────────────────────────────────┐
│  Image: image_001.jpg                   │
│  ┌───────────────────────────────────┐  │
│  │                                   │  │
│  │   [Image with bounding boxes]     │  │
│  │                                   │  │
│  │   Green boxes = High confidence   │  │
│  │   Yellow boxes = Needs review     │  │
│  │                                   │  │
│  └───────────────────────────────────┘  │
│                                          │
│  Entropy: 0.15 ✅ (Auto-accepted)       │
│  or                                      │
│  Entropy: 0.72 ⚠️ (Needs manual review) │
│                                          │
│  [< Previous] [Next >] [Skip]           │
└─────────────────────────────────────────┘
```

---

## Step 4: Review Auto-Accepted Detections (2 minutes)

### High Confidence Detections (Entropy < 0.6)

When you see **green boxes** with low entropy scores:

**Example Display:**
```
Detection: "car" 
Confidence: 0.95
Entropy: 0.15 ✅
Status: Auto-accepted
```

**What this means:**
- Model is very confident (95% sure it's a car)
- Entropy is low (0.15 << 0.6 threshold)
- **No action needed** - automatically saved
- Click "Next >" to move to next image

**Your job**: Just verify it looks correct and move on!

### Practice
1. Click through 5-10 auto-accepted images
2. Notice how the system shows entropy scores
3. See that green boxes are already labeled

---

## Step 5: Manual Labeling (3 minutes)

### Low Confidence Detections (Entropy ≥ 0.6)

When you see **yellow/orange boxes** with high entropy:

**Example Display:**
```
Detection: Unknown
Probabilities: [dog: 0.35, cat: 0.33, fox: 0.32]
Entropy: 0.98 ⚠️
Status: Requires manual review
```

**What this means:**
- Model is confused (probabilities are similar)
- Entropy is high (0.98 >> 0.6 threshold)
- **Manual labeling required**

### How to Label

1. **Right-click** on the bounding box
2. **Select correct class** from dropdown:
   ```
   ┌─────────────┐
   │ > dog       │
   │   cat       │
   │   person    │
   │   car       │
   │   bike      │
   └─────────────┘
   ```
3. **Click to confirm**
4. Box turns **blue** (manually labeled)
5. Click "Next >" to continue

### Adding New Boxes

If the model missed an object:

1. **Click "Manual Label" button**
2. **Draw a box** by clicking and dragging
3. **Select class** from dropdown
4. **Confirm** - box is saved

### Deleting Wrong Boxes

If the model detected something that doesn't exist:

1. **Right-click** on the box
2. **Select "Delete"**
3. Box is removed

### Practice
1. Label 10-15 uncertain images
2. Try adding a new box
3. Try deleting a wrong detection

---

## Step 6: Trigger Training (1 minute)

### The 30-Sample Threshold

ActiveLabelingSystem automatically trains a new model after **30 manually labeled samples**.

**Watch the bottom status bar:**
```
Training Queue: 28/30 samples
```

After you label 2 more images:
```
Training Queue: 30/30 samples ✓
Starting shadow training...
```

### What Happens During Training

1. **Background process starts** (using Ray)
2. **Status updates** appear:
   ```
   Training in progress... (Epoch 1/50)
   Training in progress... (Epoch 25/50)
   Training in progress... (Epoch 50/50)
   Evaluating shadow model...
   Promoting shadow model to active model...
   Training complete! ✓
   ```

3. **You can keep labeling** while training happens

**Time**: 5-10 minutes (GPU) or 20-30 minutes (CPU)

### Training Details

The training process:
- Uses your **30 new labels** + **10 replay buffer samples**
- Trains for **50 epochs**
- Freezes backbone (prevents forgetting)
- Validates on held-out data
- Automatically promotes if quality improves

---

## Step 7: See Model Improvement (2 minutes)

### After Training Completes

Continue labeling the next batch of images. You should notice:

**Before training:**
```
Images requiring manual review: ~40-50%
Entropy scores: Many > 0.6
```

**After training:**
```
Images requiring manual review: ~20-30%
Entropy scores: Fewer > 0.6
More auto-accepted detections
```

### Example Comparison

**Image #40 (Before Training):**
```
Detection: Unknown
Entropy: 0.85 ⚠️
Action: Manual labeling required
```

**Image #70 (After Training):**
```
Detection: "dog"
Confidence: 0.89
Entropy: 0.25 ✅
Action: Auto-accepted
```

### The Virtuous Cycle

```
More Labels → Better Model → Higher Confidence
     ↑                              ↓
     └──── Fewer Manual Reviews ────┘
```

Each training cycle:
- ✅ Improves accuracy
- ✅ Reduces entropy on similar images
- ✅ Decreases manual labeling needed

---

## Step 8: Check Your Progress

### View Statistics

Check `labels.json` to see your labeled data:

```bash
cat labels.json | python -m json.tool | head -20
```

**Expected output:**
```json
{
  "image_001.jpg": [
    {
      "bbox": [100, 200, 300, 400],
      "class": "car",
      "confidence": 0.95,
      "entropy": 0.15,
      "auto_accepted": true
    }
  ],
  "image_015.jpg": [
    {
      "bbox": [50, 100, 250, 350],
      "class": "dog",
      "confidence": 0.72,
      "entropy": 0.68,
      "auto_accepted": false,
      "manual_label": true
    }
  ]
}
```

### Check Model Versions

```bash
ls -la models/versions/
```

**Output:**
```
active_model.pt -> versions/shadow_v1736524800.pt
versions/
  shadow_v1736524800.pt  (your first trained model)
  shadow_v1736528400.pt  (second model, if you continued)
```

---

## Common Questions

### Q: What if I make a labeling mistake?

**A**: You can go back and relabel:
1. Use "< Previous" to go back
2. Right-click the box
3. Select the correct class
4. The label is updated

### Q: How do I know if training is working?

**A**: Watch for these signs:
- ✅ More images auto-accepted over time
- ✅ Lower average entropy scores
- ✅ Fewer yellow boxes, more green boxes

### Q: Can I change the entropy threshold?

**A**: Yes! Edit `src/core/entropy.py`:
```python
ENTROPY_THRESHOLD = 0.6  # Lower = more manual, Higher = more auto
```

### Q: What if training fails?

**A**: Check the terminal output for errors. Common issues:
- Out of memory → Reduce batch size or use CPU
- Ray initialization → Restart the application

---

## Next Steps

🎉 **Congratulations!** You've completed your first labeling session with ActiveLabelingSystem!

### Continue Learning:
1. **[[Core Concepts](https://claude.ai/chat/Core-Concepts)](Core-Concepts)** - Understand the theory behind active learning
2. **[[Labeling Workflow](https://claude.ai/chat/Labeling-Workflow)](Labeling-Workflow)** - Advanced labeling techniques
3. **[[System Architecture](https://claude.ai/chat/System-Architecture)](System-Architecture)** - How ActiveLabelingSystem works internally

### Continue Labeling:
- Keep going through your dataset
- After each training cycle, note the improvement
- Export final labels when done (see Exporting Labels)

### Best Practices:
- ✅ Label in batches of 30-50 at a time
- ✅ Take breaks between training cycles
- ✅ Verify auto-accepted labels periodically
- ✅ Keep high-quality standards for manual labels

---

## Troubleshooting This Tutorial

| Issue | Solution |
|-------|----------|
| No images appear | Check image format (jpg, png) and path |
| All images need manual review | Expected for first batch - model will improve |
| Training never triggers | Need 30 manual labels (auto-accepted don't count) |
| Training takes too long | Normal on CPU (20-30 min), use GPU if available |
| Model not improving | Check label quality and variety |

For more help, see [[Troubleshooting & FAQ]](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Troubleshooting-&-FAQ).

---

*Tutorial complete! You're now ready to use ActiveLabelingSystem on real projects!* 🚀