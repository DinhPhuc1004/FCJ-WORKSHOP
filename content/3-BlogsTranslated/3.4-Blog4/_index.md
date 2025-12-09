---
title: "Blog 4"
date: 2025-09-08T10:00:00+07:00
weight: 4
chapter: false
pre: "<b> 3.4 </b>"
---

# Revolutionizing games with small language model AI companions

Integrating **generative AI directly into games** often faces challenges with **latency, compute resources, and infrastructure costs**. A more efficient approach is to use a **mobile companion application** running **Small Language Models (SLM)** on the player's device.  
Instead of requiring the game engine or console to handle AI inference, the companion app **offloads AI compute to the smartphone**, while maintaining a seamless player experience.

This solution is especially suitable for games with a **high learning curve** (simulator, strategy, MMO), where players often quit before reaching advanced or multiplayer content. The **AI companion** acts as a personalized *player coach*, lowering the learning barrier and increasing long-term engagement.

---

## Architecture Guidelines

The core change is to **separate AI from the game runtime** and deploy it as an agent ecosystem running on the **edge (smartphone)**, with **cloud** support as needed.

* The game engine provides **game state** and receives **AI feedback**
* The mobile app handles SLM inference, context management, and player interaction
* The cloud is used for larger models, training, analytics, or governance

The solution follows an **agentic + event-driven architecture**, allowing components to be developed and scaled independently.

---

## Agentic Microservices Features

The AI companion system follows microservices principles:

* Small, specialized, autonomous
* Flexible integration via API and events
* Can be deployed flexibly on **edge** or **cloud**
* Often operates in **event-driven workflows**

When defining agent boundaries, consider:

* **Technical:** inference performance, latency, offline capability
* **Functional:** coaching, guidance, translation, analytics
* **Organizational:** development speed, independent testing and updates from the main game
