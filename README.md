<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1000&color=7F77DD&center=true&vCenter=true&width=700&lines=Self-Supervised+Deep+Learning+%7C+Wav2Vec+2.0;Stochastic+Degradation+%7C+Phase-Type+Distributions;Continuous-Time+Markov+Chains+%7C+CTMC)](https://git.io/typing-svg)

</div>

---

<div align="center">

### ⚡ About This Repository

This repository contains the code and final report for my B.Tech Project: **Preventive Maintenance Strategy for BLDC Motors of UAV Systems**. The project tackles the problem of data scarcity in aviation reliability by replacing expensive run-to-failure (RTF) datasets with a novel, unsupervised machine learning framework. By adapting self-supervised transformer architectures (like Wav2Vec 2.0) into autoencoders, we derive a continuous acoustic Health Index (HI) from healthy motor sounds. This metric is then mapped into a rigorous stochastic framework using Phase-Type (PH) distributions and Continuous-Time Markov Chains (CTMC) to predict Remaining Useful Life (RUL).

</div>

---

<div align="center">

### 🛠 Tech Stack

</div>

<div align="center">

![Python](https://img.shields.io/badge/Python-0d1117?style=for-the-badge&logo=python&logoColor=7F77DD)
![PyTorch](https://img.shields.io/badge/PyTorch-0d1117?style=for-the-badge&logo=pytorch&logoColor=1D9E75)
![Hugging Face](https://img.shields.io/badge/HuggingFace-0d1117?style=for-the-badge&logo=huggingface&logoColor=7F77DD)
![NumPy](https://img.shields.io/badge/NumPy-0d1117?style=for-the-badge&logo=numpy&logoColor=378ADD)
![SciPy](https://img.shields.io/badge/SciPy-0d1117?style=for-the-badge&logo=scipy&logoColor=1D9E75)

</div>

---

<div align="center">

### 🚀 Architecture & Modules Overview

</div>

#### 🔊 Acoustic Autoencoders
Implementation of self-supervised models adapted for anomaly detection via reconstruction error. 
* Contains the codebase for processing raw waveforms and Mel-spectrograms.
* Includes **Audio Spectrogram Transformer (AST)** and **Wav2Vec 2.0** (Transfer Learning & From-Scratch) architectures acting as encoders with custom Conv1D/Conv2D decoders.
* Formulates the continuous Health Index (HI) using a probabilistic exponential mapping of Z-scores to reliably isolate propeller and bearing faults.

#### 🧮 Stochastic Prognostics & MAM
Mathematical engines for modeling the degradation process without requiring continuous Run-to-Failure (RTF) telemetry.
* Uses the **Expectation-Maximization (EM) algorithm** to learn latent Markovian topologies and parameterize **Phase-Type (PH) distributions** from interval-censored snapshot data.
* Applies **Matrix Analytic Methods (MAM)** to resolve complex integro-differential survival equations into highly tractable matrix exponential operations.
* Derives exact statistical moments for theoretical **Remaining Useful Life (RUL)** confidence intervals.

#### 📈 Synthetic RTF Bootstrapping
A dedicated simulation pipeline that leverages the fitted Continuous-Time Markov Chains (CTMC).
* Generates artificial, non-linear degradation paths to simulate continuous, irreversible mechanical wear (both progressive aging and sudden shock faults).
* Enforces physical minimum-rectification constraints against injected acoustic sensor noise, producing massive datasets that can be used to train future supervised deep learning models.

#### 📄 BTP Documentation
Contains the full `BTP_End_Term_Report.pdf` detailing the comprehensive literature review, mathematical formulations, experimental setups across multiple A2212 BLDC motors, and structural validation via Jackson's multi-state prevalence testing.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1D9E75,50:7F77DD,100:0d1117&height=100&section=footer" alt="footer" />

</div>
