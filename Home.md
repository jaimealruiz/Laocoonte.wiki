# LAOCOONTE: Intelligent Intrusion Detection System (IDS)

> **“Timeo Danaos et dona ferentes”**

![Laocoonte Banner](https://github.com/jaimealruiz/Laocoonte/blob/main/results/laocoonte_banner.png)

## Introduction

**LAOCOONTE** is an **Intrusion Detection System (IDS)** designed to **identify anomalies in network traffic**, with a particular focus on detecting threats such as **DDoS attacks and emerging cyber threats**. By leveraging a **Convolutional Autoencoder (CNN 1D) for feature extraction** and a **One-Class SVM for anomaly detection**, the system aims to provide **adaptive security capabilities**.

Unlike traditional signature-based approaches, which rely on known attack patterns, **LAOCOONTE learns from normal network behavior**. This allows it to detect previously unseen threats, making it well-suited to the **rapidly evolving landscape of cybersecurity**.

---

## Motivation

In the **ever-changing landscape of cyber threats**, attackers continuously develop **new techniques, exploits, and evasion mechanisms** to bypass conventional security measures. Traditional IDS solutions that rely solely on **predefined signatures or heuristics** often struggle to keep up, leaving organizations exposed to **zero-day attacks and novel intrusion tactics**.

The core philosophy behind **LAOCOONTE** is to shift from **reactive to proactive detection**. Instead of relying on prior knowledge of specific threats, our system **learns what is normal network behavior** and detects deviations **without requiring predefined attack signatures**. This capability ensures that **even unknown attack vectors or emerging cyber threats can be flagged as anomalies**, providing an additional layer of resilience against **future, unpredictable attack strategies**.

This approach is crucial in a world where **cybercriminals constantly evolve**, and relying on outdated detection mechanisms means **always being one step behind the adversary**.

---

## Why "Laocoonte"?

The project takes its name from **Laocoön**, the Trojan priest in **Virgil’s Aeneid**, who famously warned against the hidden threat of the **Trojan Horse** with the words:

> *“Timeo Danaos et dona ferentes”*  
> *("I fear the Greeks, even when they bring gifts.")*

Just as **Laocoön** recognized a threat disguised as a gift, **our IDS is designed to detect malicious activity hidden within seemingly normal network traffic**. In modern cybersecurity, threats often disguise themselves within legitimate communication patterns, making **anomaly detection a crucial component in preventing sophisticated attacks**.

---

## Project Scope

The LAOCOONTE system consists of two core components:

1. **Autoencoder-based Feature Extraction:**  
   - Learns a compact latent representation of normal network traffic.  
   - Helps reduce dimensionality and extract meaningful features.  

2. **One-Class SVM for Anomaly Detection:**  
   - Trained only on normal traffic to recognize deviations.  
   - Capable of detecting unknown attack patterns without prior knowledge.

The combination of these techniques results in **an adaptive, scalable, and efficient anomaly detection system**, suitable for **modern cybersecurity challenges**.

---

## Status & Roadmap

The project is currently in active development, with continuous refinements in:

✅ **Optimization of the Autoencoder's latent space representations.**  
✅ **Hyperparameter tuning of the One-Class SVM for improved recall.**  
🔄 **Fine-tuning feature selection and dimensionality reduction.**  
🔄 **Benchmarking performance across different network environments.**  

Stay tuned for updates and contributions!

---

## Get Involved

We welcome contributions, discussions, and feedback from the cybersecurity and machine learning communities. If you're interested in **network anomaly detection, AI-driven cybersecurity, or IDS research**, feel free to **open discussions** in the Issues section.

---
