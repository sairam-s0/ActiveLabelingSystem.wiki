# LabelOps Wiki

Welcome to **LabelOps** - an AI-assisted data labeling system that uses active learning to reduce manual annotation effort by **60-80%**.

## 🚀 Quick Navigation

### 📖 Getting Started
- **[Overview](https://github.com/sairam-s0/LabelOps/wiki/Overview)** - What is LabelOps and why use it?
- **[Getting Started](https://github.com/sairam-s0/LabelOps/wiki/Getting-Started)** - Installation and first steps
- **[Quick Start Tutorial](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial)** - 10-minute hands-on demo

### 💡 Understanding LabelOps
- **[Core Concepts](https://github.com/sairam-s0/LabelOps/wiki/Core-Concepts)** - How active learning works and why it's effective

### 📋 Using LabelOps
- **[Labeling Workflow](https://github.com/sairam-s0/LabelOps/wiki/Labeling-Workflow)** - Complete guide to labeling your data

### 🏗️ Technical
- **[System Architecture](https://github.com/sairam-s0/LabelOps/wiki/System-Architecture)** - High-level design and components

### 🆘 Support
- **[Troubleshooting & FAQ](https://github.com/sairam-s0/LabelOps/wiki/Troubleshooting-and-FAQ)** - Common issues and questions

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

1. **[Install LabelOps](https://github.com/sairam-s0/LabelOps/wiki/Getting-Started)** - Get up and running in 5 minutes
2. **[Run the Quick Tutorial](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial)** - 10-minute hands-on demo
3. **[Understand the Workflow](https://github.com/sairam-s0/LabelOps/wiki/Labeling-Workflow)** - Learn the labeling process
4. **[Read Core Concepts](https://github.com/sairam-s0/LabelOps/wiki/Core-Concepts)** - Understand why it works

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

- **Having issues?** → Check [Troubleshooting](https://github.com/sairam-s0/LabelOps/wiki/Troubleshooting-and-FAQ)
- **Want examples?** → See [Quick Start Tutorial](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial)
- **Technical details?** → Read [System Architecture](https://github.com/sairam-s0/LabelOps/wiki/System-Architecture)
- **Report bugs** → [GitHub Issues](https://github.com/sairam-s0/LabelOps/issues)

---

## 📚 Complete Documentation Index

### Essentials
1. [Overview](https://github.com/sairam-s0/LabelOps/wiki/Overview) - Introduction and capabilities
2. [Getting Started](https://github.com/sairam-s0/LabelOps/wiki/Getting-Started) - Installation guide
3. [Quick Start Tutorial](https://github.com/sairam-s0/LabelOps/wiki/Quick-Start-Tutorial) - Hands-on walkthrough

### Concepts
4. [Core Concepts](https://github.com/sairam-s0/LabelOps/wiki/Core-Concepts) - Active learning explained
5. [Labeling Workflow](https://github.com/sairam-s0/LabelOps/wiki/Labeling-Workflow) - How to label data

### Technical
6. [System Architecture](https://github.com/sairam-s0/LabelOps/wiki/System-Architecture) - Design and components
7. [Troubleshooting & FAQ](https://github.com/sairam-s0/LabelOps/wiki/Troubleshooting-and-FAQ) - Common issues

---

## 🔗 Links

- **GitHub Repository**: [sairam-s0/LabelOps](https://github.com/sairam-s0/LabelOps)
- **Report Issues**: [GitHub Issues](https://github.com/sairam-s0/LabelOps/issues)
- **License**: Apache 2.0

---

*Last updated: January 2026 | Version: v2.3*.