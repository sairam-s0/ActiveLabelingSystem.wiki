# LabelOps Wiki

Welcome to **LabelOps** — an AI-assisted data labeling system that uses active learning to reduce manual annotation effort by **60–80%**.

## 🚀 Quick Navigation

### 📖 Getting Started
- **[Overview](Overview)** — What is LabelOps and why use it?
- **[Getting Started](Getting-Started)** — Installation and first steps
- **[Quick Start Tutorial](Quick-Start-Tutorial)** — 10-minute hands-on demo

### 💡 Understanding LabelOps
- **[Core Concepts](Core-Concepts)** — How active learning works and why it's effective

### 📋 Using LabelOps
- **[Labeling Workflow](Labeling-Workflow)** — Complete guide to labeling your data

### 🏗️ Technical
- **[System Architecture](System-Architecture)** — High-level design and components

### 🆘 Support
- **[Troubleshooting and FAQ](Troubleshooting-and-FAQ)** — Common issues and questions

---

## What is LabelOps?

LabelOps is a **local-first, AI-assisted data labeling system** that implements active learning to minimize manual annotation effort. Instead of labeling every image in a dataset, LabelOps identifies only the most informative samples — typically reducing required labeling work by **60–80%**.

### The Core Principle

**Label what matters, auto-accept the rest.**

- 🎯 **Uncertain predictions** (high entropy ≥ 0.6) → Manual review required  
- ✅ **Confident predictions** (low entropy < 0.6) → Automatically accepted  
- 🔄 **Continuous learning** → Model improves as you label  

### Key Benefits

| Feature | Benefit |
|------|--------|
| ⚡ **Save Time** | Only label confusing samples |
| 🧠 **Smart Learning** | Background training |
| 🔒 **Private & Local** | No cloud dependency |
| 🎯 **Production-Ready** | YOLOv8 + versioning |
| 🔄 **Continual Improvement** | Learns from every label |

---

## 🎯 Quick Start

1. **[Install LabelOps](Getting-Started)**  
2. **[Run the Quick Tutorial](Quick-Start-Tutorial)**  
3. **[Understand the Workflow](Labeling-Workflow)**  
4. **[Read Core Concepts](Core-Concepts)**  

---

## 🆘 Need Help?

- **Issues?** → [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
- **Examples?** → [Quick Start Tutorial](Quick-Start-Tutorial)
- **Internals?** → [System Architecture](System-Architecture)
- **Bugs?** → https://github.com/sairam-s0/LabelOps/issues

---

*Last updated: January 2026 | Version: v2.3*
