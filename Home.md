<html>
<body>
<!--StartFragment--><html><head></head><body><h1>LabelOps Wiki</h1>
<p>Welcome to <strong>LabelOps</strong> - an AI-assisted data labeling system that uses active learning to reduce manual annotation effort by <strong>60-80%</strong>.</p>
<h2>🚀 Quick Navigation</h2>
<h3>📖 Getting Started</h3>
<ul>
<li><strong><a href="https://github.com/sairam-s0/LabelOps/wiki/Overview">Overview</a></strong> - What is LabelOps and why use it?</li>
<li><strong><a href="https://github.com/sairam-s0/LabelOps/wiki/Getting-Started">Getting Started</a></strong> - Installation and first steps</li>
<li><strong><a href="https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial">Quick Start Tutorial</a></strong> - 10-minute hands-on demo</li>
</ul>
<h3>💡 Understanding LabelOps</h3>
<ul>
<li><strong><a href="https://github.com/sairam-s0/LabelOps/wiki/Core-Concepts">Core Concepts</a></strong> - How active learning works and why it's effective</li>
</ul>
<h3>📋 Using LabelOps</h3>
<ul>
<li><strong><a href="https://github.com/sairam-s0/LabelOps/wiki/Labeling-Workflow">Labeling Workflow</a></strong> - Complete guide to labeling your data</li>
</ul>
<h3>🏗️ Technical</h3>
<ul>
<li><strong><a href="https://github.com/sairam-s0/LabelOps/wiki/System-Architecture">System Architecture</a></strong> - High-level design and components</li>
</ul>
<h3>🆘 Support</h3>
<ul>
<li><strong><a href="https://github.com/sairam-s0/LabelOps/wiki/Troubleshooting-and-FAQ">Troubleshooting &amp; FAQ</a></strong> - Common issues and questions</li>
</ul>
<hr>
<h2>What is LabelOps?</h2>
<p>LabelOps is a <strong>local-first, AI-assisted data labeling system</strong> that implements active learning to minimize manual annotation effort. Instead of requiring you to label every image in a dataset, LabelOps identifies only the most informative samples—typically reducing required labeling work by <strong>60-80%</strong>.</p>
<h3>The Core Principle</h3>
<p><strong>Label what matters, auto-accept the rest.</strong></p>
<ul>
<li>🎯 <strong>Uncertain predictions</strong> (high entropy ≥ 0.6) → Manual review required</li>
<li>✅ <strong>Confident predictions</strong> (low entropy &lt; 0.6) → Automatically accepted</li>
<li>🔄 <strong>Continuous learning</strong> → Model improves as you label</li>
</ul>
<h3>Key Benefits</h3>

Feature | Benefit
-- | --
⚡ Save Time | Only label confusing samples, skip the obvious ones
🧠 Smart Learning | Model trains automatically in the background
🔒 Private & Local | All processing happens on your computer
🎯 Production-Ready | Built on YOLOv8 with versioning and rollback
🔄 Continual Improvement | Each label makes the system smarter


<h3>Quick Stats</h3>
<ul>
<li><strong>Labeling Reduction</strong>: 60-80% less manual work</li>
<li><strong>Training Trigger</strong>: Every 30 new labels</li>
<li><strong>Training Time</strong>: 5-10 min (GPU) or 20-30 min (CPU)</li>
<li><strong>Entropy Threshold</strong>: 0.6 (auto vs manual decision boundary)</li>
<li><strong>Replay Buffer</strong>: 200 samples (prevents forgetting)</li>
</ul>
<hr>
<h2>🎯 Quick Start</h2>
<p>Want to try LabelOps right now? Follow these steps:</p>
<ol>
<li><strong><a href="https://github.com/sairam-s0/LabelOps/wiki/Getting-Started">Install LabelOps</a></strong> - Get up and running in 5 minutes</li>
<li><strong><a href="https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial">Run the Quick Tutorial</a></strong> - 10-minute hands-on demo</li>
<li><strong><a href="https://github.com/sairam-s0/LabelOps/wiki/Labeling-Workflow">Understand the Workflow</a></strong> - Learn the labeling process</li>
<li><strong><a href="https://github.com/sairam-s0/LabelOps/wiki/Core-Concepts">Read Core Concepts</a></strong> - Understand why it works</li>
</ol>
<hr>
<h2>🛠️ Technology Stack</h2>
<p>LabelOps is built on proven, production-ready technologies:</p>
<ul>
<li><strong>Python</strong> 3.8-3.11</li>
<li><strong>YOLOv8</strong> (Ultralytics) - Object detection</li>
<li><strong>Ray</strong> - Distributed training</li>
<li><strong>PyQt6</strong> - Desktop GUI</li>
<li><strong>PyTorch</strong> - Deep learning backend</li>
</ul>
<hr>
<h2>📊 How It Works (30-Second Overview)</h2>
<ol>
<li><strong>Load images</strong> → System runs initial predictions</li>
<li><strong>Entropy analysis</strong> → Calculates confidence for each detection</li>
<li><strong>Smart routing</strong>:
<ul>
<li>High confidence → Auto-accept ✅</li>
<li>Low confidence → Manual review 🔍</li>
</ul>
</li>
<li><strong>Background training</strong> → Model improves every 30 labels</li>
<li><strong>Repeat</strong> → Less manual work needed over time</li>
</ol>
<hr>
<h2>🆘 Need Help?</h2>
<ul>
<li><strong>Having issues?</strong> → Check <a href="https://github.com/sairam-s0/LabelOps/wiki/Troubleshooting-and-FAQ">Troubleshooting</a></li>
<li><strong>Want examples?</strong> → See <a href="https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial">Quick Start Tutorial</a></li>
<li><strong>Technical details?</strong> → Read <a href="https://github.com/sairam-s0/LabelOps/wiki/System-Architecture">System Architecture</a></li>
<li><strong>Report bugs</strong> → <a href="https://github.com/sairam-s0/LabelOps/issues">GitHub Issues</a></li>
</ul>
<hr>
<h2>📚 Complete Documentation Index</h2>
<h3>Essentials</h3>
<ol>
<li><a href="https://github.com/sairam-s0/LabelOps/wiki/Overview">Overview</a> - Introduction and capabilities</li>
<li><a href="https://github.com/sairam-s0/LabelOps/wiki/Getting-Started">Getting Started</a> - Installation guide</li>
<li><a href="https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial">Quick Start Tutorial</a> - Hands-on walkthrough</li>
</ol>
<h3>Concepts</h3>
<ol start="4">
<li><a href="https://github.com/sairam-s0/LabelOps/wiki/Core-Concepts">Core Concepts</a> - Active learning explained</li>
<li><a href="https://github.com/sairam-s0/LabelOps/wiki/Labeling-Workflow">Labeling Workflow</a> - How to label data</li>
</ol>
<h3>Technical</h3>
<ol start="6">
<li><a href="https://github.com/sairam-s0/LabelOps/wiki/System-Architecture">System Architecture</a> - Design and components</li>
<li><a href="https://github.com/sairam-s0/LabelOps/wiki/Troubleshooting-and-FAQ">Troubleshooting &amp; FAQ</a> - Common issues</li>
</ol>
<hr>
<h2>🔗 Links</h2>
<ul>
<li><strong>GitHub Repository</strong>: <a href="https://github.com/sairam-s0/LabelOps">sairam-s0/LabelOps</a></li>
<li><strong>Report Issues</strong>: <a href="https://github.com/sairam-s0/LabelOps/issues">GitHub Issues</a></li>
<li><strong>License</strong>: Apache 2.0</li>
</ul>
<hr>
<p><em>Last updated: January 2026 | Version: v2.3</em></p></body></html><!--EndFragment-->
</body>
</html># LabelOps Wiki

Welcome to **LabelOps** - an AI-assisted data labeling system that uses active learning to reduce manual annotation effort by **60-80%**.

## 🚀 Quick Navigation

### 📖 Getting Started
- **[[Overview](https://github.com/sairam-s0/LabelOps/wiki/Overview)](https://github.com/sairam-s0/LabelOps/wiki/Overview)** - What is LabelOps and why use it?
- **[[Getting Started](https://github.com/sairam-s0/LabelOps/wiki/Getting-Started)](https://github.com/sairam-s0/LabelOps/wiki/Getting-Started)** - Installation and first steps
- **[[Quick Start Tutorial](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial)](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial)** - 10-minute hands-on demo

### 💡 Understanding LabelOps
- **[[Core Concepts](https://github.com/sairam-s0/LabelOps/wiki/Core-Concepts)](https://github.com/sairam-s0/LabelOps/wiki/Core-Concepts)** - How active learning works and why it's effective

### 📋 Using LabelOps
- **[[Labeling Workflow](https://github.com/sairam-s0/LabelOps/wiki/Labeling-Workflow)](https://github.com/sairam-s0/LabelOps/wiki/Labeling-Workflow)** - Complete guide to labeling your data

### 🏗️ Technical
- **[[System Architecture](https://github.com/sairam-s0/LabelOps/wiki/System-Architecture)](https://github.com/sairam-s0/LabelOps/wiki/System-Architecture)** - High-level design and components

### 🆘 Support
- **[[Troubleshooting & FAQ](https://github.com/sairam-s0/LabelOps/wiki/Troubleshooting-and-FAQ)](https://github.com/sairam-s0/LabelOps/wiki/Troubleshooting-and-FAQ)** - Common issues and questions

---

## What is LabelOps?

LabelOps is a **local-first, AI-assisted data labeling system** that implements active learning to minimize manual annotation effort. Instead of requiring you to label every image in a dataset, LabelOps identifies only the most informative samples—typically reducing required labeling work by **60-80%**.

### The Core Principle

**Label what matters, auto-accept the rest.**

- 🎯 **Uncertain predictions** (high entropy ≥ 0.6) → Manual review required
- ✅ **Confident predictions** (low entropy < 0.6) → Automatically accepted
- 🔄 **Continuous learning** → Model improves as you label

### Key Benefits

| Feature | Benefit |
|---------|---------|
| ⚡ **Save Time** | Only label confusing samples, skip the obvious ones |
| 🧠 **Smart Learning** | Model trains automatically in the background |
| 🔒 **Private & Local** | All processing happens on your computer |
| 🎯 **Production-Ready** | Built on YOLOv8 with versioning and rollback |
| 🔄 **Continual Improvement** | Each label makes the system smarter |

### Quick Stats

- **Labeling Reduction**: 60-80% less manual work
- **Training Trigger**: Every 30 new labels
- **Training Time**: 5-10 min (GPU) or 20-30 min (CPU)
- **Entropy Threshold**: 0.6 (auto vs manual decision boundary)
- **Replay Buffer**: 200 samples (prevents forgetting)

---

## 🎯 Quick Start

Want to try LabelOps right now? Follow these steps:

1. **[[Install LabelOps](https://github.com/sairam-s0/LabelOps/wiki/Getting-Started)](https://github.com/sairam-s0/LabelOps/wiki/Getting-Started)** - Get up and running in 5 minutes
2. **[[Run the Quick Tutorial](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial)](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial)** - 10-minute hands-on demo
3. **[[Understand the Workflow](https://github.com/sairam-s0/LabelOps/wiki/Labeling-Workflow)](https://github.com/sairam-s0/LabelOps/wiki/Labeling-Workflow)** - Learn the labeling process
4. **[[Read Core Concepts](https://github.com/sairam-s0/LabelOps/wiki/Core-Concepts)](https://github.com/sairam-s0/LabelOps/wiki/Core-Concepts)** - Understand why it works

---

## 🛠️ Technology Stack

LabelOps is built on proven, production-ready technologies:

- **Python** 3.8-3.11
- **YOLOv8** (Ultralytics) - Object detection
- **Ray** - Distributed training
- **PyQt6** - Desktop GUI
- **PyTorch** - Deep learning backend

---

## 📊 How It Works (30-Second Overview)

1. **Load images** → System runs initial predictions
2. **Entropy analysis** → Calculates confidence for each detection
3. **Smart routing**:
   - High confidence → Auto-accept ✅
   - Low confidence → Manual review 🔍
4. **Background training** → Model improves every 30 labels
5. **Repeat** → Less manual work needed over time

---

## 🆘 Need Help?

- **Having issues?** → Check [[Troubleshooting](https://github.com/sairam-s0/LabelOps/wiki/Troubleshooting-and-FAQ)](https://github.com/sairam-s0/LabelOps/wiki/Troubleshooting-and-FAQ)
- **Want examples?** → See [[Quick Start Tutorial](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial)](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial)
- **Technical details?** → Read [[System Architecture](https://github.com/sairam-s0/LabelOps/wiki/System-Architecture)](https://github.com/sairam-s0/LabelOps/wiki/System-Architecture)
- **Report bugs** → [[GitHub Issues](https://github.com/sairam-s0/LabelOps/issues)](https://github.com/sairam-s0/LabelOps/issues)

---

## 📚 Complete Documentation Index

### Essentials
1. [[Overview](https://github.com/sairam-s0/LabelOps/wiki/Overview)](https://github.com/sairam-s0/LabelOps/wiki/Overview) - Introduction and capabilities
2. [[Getting Started](https://github.com/sairam-s0/LabelOps/wiki/Getting-Started)](https://github.com/sairam-s0/LabelOps/wiki/Getting-Started) - Installation guide
3. [[Quick Start Tutorial](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial)](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial) - Hands-on walkthrough

### Concepts
4. [[Core Concepts](https://github.com/sairam-s0/LabelOps/wiki/Core-Concepts)](https://github.com/sairam-s0/LabelOps/wiki/Core-Concepts) - Active learning explained
5. [[Labeling Workflow](https://github.com/sairam-s0/LabelOps/wiki/Labeling-Workflow)](https://github.com/sairam-s0/LabelOps/wiki/Labeling-Workflow) - How to label data

### Technical
6. [[System Architecture](https://github.com/sairam-s0/LabelOps/wiki/System-Architecture)](https://github.com/sairam-s0/LabelOps/wiki/System-Architecture) - Design and components
7. [[Troubleshooting & FAQ](https://github.com/sairam-s0/LabelOps/wiki/Troubleshooting-and-FAQ)](https://github.com/sairam-s0/LabelOps/wiki/Troubleshooting-and-FAQ) - Common issues

---

## 🔗 Links

- **GitHub Repository**: [[sairam-s0/LabelOps](https://github.com/sairam-s0/LabelOps)](https://github.com/sairam-s0/LabelOps)
- **Report Issues**: [[GitHub Issues](https://github.com/sairam-s0/LabelOps/issues)](https://github.com/sairam-s0/LabelOps/issues)
- **License**: Apache 2.0

---

*Last updated: January 2026 | Version: v2.3*