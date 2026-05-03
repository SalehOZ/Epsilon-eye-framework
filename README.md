# Epsilon Eye: Deterministic Monocular Metric Depth Framework

This repository contains the foundational mathematical framework for "Epsilon Eye," a purely deterministic approach to solving scale ambiguity in monocular vision systems.

## The Core Problem
Current computer vision approaches heavily rely on correlative deep learning models to estimate metric depth from monocular cameras. This statistical 'guessing' fundamentally fails to achieve physical determinism and struggles with accurate kinematic state extraction, resulting in unpredictable scale ambiguity.

## The Proposed Solution
The Epsilon Eye framework introduces a novel mathematical architecture that entirely bypasses correlative depth estimation. By leveraging pure deterministic geometry and physics, the framework successfully extracts:
- Exact metric depth (physical dimensions).
- Full kinematic variables (velocity, acceleration, spatial positioning).
- All achieved utilizing only **4 frames per second**.

## Whitepaper / Mathematical Framework
The detailed theoretical formulation, proofs, and mathematical models are documented in the provided PDF.

📄 **[Read the Full Mathematical Framework (PDF)](./Epsilon_Eye_Mathematical_Framework_v1.pdf)**

## Request for Peer Review
This framework is currently in the peer-review phase. I am actively seeking rigorous critique from experts in computer vision, autonomous systems, and physics-informed neural networks (PINNs) to stress-test the mathematical proofs. 

*If you find any theoretical blind spots or logical flaws, please open an Issue or contact me directly.*
