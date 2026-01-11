# ActiveLabelingSystem Wiki

Welcome to **ActiveLabelingSystem** - an AI-assisted data labeling system that uses active learning to reduce manual annotation effort by **60-80%**.

## 🚀 Quick Navigation

### 📖 Getting Started
- **[Overview](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Overview)** - What is ActiveLabelingSystem and why use it?
- **[Getting Started](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Getting-Started)** - Installation and first steps
- **[Quick Start Tutorial](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Quick-Start-Tutorial)** - 10-minute hands-on demo

### 💡 Understanding ActiveLabelingSystem
- **[Core Concepts](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Core-Concepts)** - How active learning works and why it's effective

### 📋 Using ActiveLabelingSystem
- **[Labeling Workflow](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Labeling-Workflow)** - Complete guide to labeling your data

### 🏗️ Technical
- **[Core Concepts](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Core Concepts)** - Design and components

### 🆘 Support
- **[Troubleshooting & FAQ](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Troubleshooting-and-FAQ)** - Common issues and questions

---

## What is ActiveLabelingSystem?

ActiveLabelingSystem is a **local-first, AI-assisted data labeling system** that implements active learning to minimize manual annotation effort. Instead of requiring you to label every image in a dataset, ActiveLabelingSystem identifies only the most informative samples—typically reducing required labeling work by **60-80%**.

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

Want to try ActiveLabelingSystem right now? Follow these steps:

1. **[Install ActiveLabelingSystem](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Getting-Started)** - Get up and running in 5 minutes
2. **[Run the Quick Tutorial](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Quick-Start-Tutorial)** - 10-minute hands-on demo
3. **[Understand the Workflow](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Labeling-Workflow)** - Learn the labeling process
4. **[Read Core Concepts](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Core-Concepts)** - Understand why it works

---

## 🛠️ Technology Stack

ActiveLabelingSystem is built on proven, production-ready technologies:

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

- **Having issues?** → Check [Troubleshooting](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Troubleshooting-and-FAQ)
- **Want examples?** → See [Quick Start Tutorial](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Quick-Start-Tutorial)
- **Technical details?** → Read [System Architecture](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/System-Architecture)
- **Report bugs** → [GitHub Issues](https://github.com/sairam-s0/ActiveLabelingSystem/issues)

---

## 📚 Complete Documentation Index

### Essentials
1. [Overview](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Overview) - Introduction and capabilities
2. [Getting Started](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Getting-Started) - Installation guide
3. [Quick Start Tutorial](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Quick-Start-Tutorial) - Hands-on walkthrough

### Concepts

4. [Labeling Workflow](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Labeling-Workflow) - How to label data

### Technical
5. [Core Concepts](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Core-Concepts) - Active learning explained
6. [Troubleshooting & FAQ](https://github.com/sairam-s0/ActiveLabelingSystem/wiki/Troubleshooting-and-FAQ) - Common issues

---

## 🔗 Links

- **GitHub Repository**: [sairam-s0/ActiveLabelingSystem](https://github.com/sairam-s0/ActiveLabelingSystem)
- **Report Issues**: [GitHub Issues](https://github.com/sairam-s0/ActiveLabelingSystem/issues)
- **License**: Apache 2.0

---

*Last updated: January 2026 *.