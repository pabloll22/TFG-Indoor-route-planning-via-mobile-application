# TFG-Indoor-route-planning-via-mobile-application

# 📍 Indoor Route Planning via Mobile Application

![Grade](https://img.shields.io/badge/Grade-9.9%2F10%20(Honors)-brightgreen)
![Kotlin](https://img.shields.io/badge/Android-Kotlin%20%26%20Compose-7F52FF?logo=kotlin&logoColor=white)
![Node.js](https://img.shields.io/badge/Backend-Node.js%20%26%20Express-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?logo=mongodb&logoColor=white)

> **B.Sc. Thesis in Computer Engineering — University of Málaga (2026)**  
> Awarded **9.9/10 with Highest Distinction (*Matrícula de Honor*)**.

An end-to-end indoor positioning and navigation ecosystem designed to bring GPS-like guidance inside complex university buildings using Bluetooth Low Energy (BLE) beacons, sensor fusion, and graph routing.

---

### 🎥 Live Demo & Screenshots

<!-- Arrastra aquí tu archivo .mp4 de prueba de campo para que GitHub cree el reproductor -->
[![Watch Demo on LinkedIn](https://img.shields.io/badge/▶%20Watch%20Field%20Test%20Demo-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://lnkd.in/p/eGv8ZafU)

| Dashboard & Roles | Indoor Map & A* Routing | Academic Schedule Sync |
| :---: | :---: | :---: |
| <img width="240" alt="Dashboard-Alumno" src="https://github.com/user-attachments/assets/883e33f6-9b07-47f2-a650-22fa4ea9e80f" /> | <img width="240" alt="Buscador-Iniciar Ruta" src="https://github.com/user-attachments/assets/acf63449-b813-4d50-80d7-745ddf5684ac" />
 | <img width="240" alt="Mis Clases (Horario)" src="https://github.com/user-attachments/assets/4c9fb916-28f8-4025-83f9-b2260bbaff1a" />|

---

### 🚀 Key Engineering Highlights

* **Hybrid Positioning Engine:** Combines **Weighted Centroid Localization (WCL)** and **Trilateration** to overcome BLE signal multipath interference, stabilized via multi-stage **EMA filters**, floor-change hysteresis, and kinematic clamping.
* **Smart & Accessible Routing:** Custom **A\* pathfinding** over building graphs with dynamic edge-weighting to automatically avoid stairs for reduced-mobility users, plus native **Text-to-Speech (TTS)** voice guidance.
* **Reactive Native UI:** Built 100% in **Kotlin** using **Jetpack Compose**, Coroutines (non-blocking I/O), and ML Kit OCR for student ID verification.
* **Modular REST API (`/backend`):** Stateless **Node.js + Express** server with JWT authentication, RBAC, and denormalized **MongoDB** topological documents for single-request map loading.

---

### 🔗 Ecosystem & Documentation

* 💻 **Web Admin Panel & SVG Map Editor:** [tfg-admin-web](https://github.com/pabloll22/tfg-admin-web)
* 📄 **Full B.Sc. Thesis Memoria (PDF):** [Read Documentation (Spanish)]([TFG-Pablo López López.pdf](https://github.com/user-attachments/files/35686648/TFG-Pablo.Lopez.Lopez.pdf)
)


