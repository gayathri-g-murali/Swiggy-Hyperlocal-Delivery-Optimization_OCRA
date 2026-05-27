# 🛵 GeoAI-Driven Predictive Hyperlocal Delivery Optimization for Swiggy (Oachira Region)

An advanced geospatial data science project that simulates and optimizes Swiggy's hyperlocal food delivery network in the Oachira region, Kollam, Kerala, India. This project implements spatial analysis, real-time ETA calculation, and dynamic Order Batching to reduce fleet costs and optimize delivery operations.

---

## 🛠️ Tech Stack & Core Libraries Used

Here are the key technologies and frameworks powered in this optimization engine:

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Folium](https://img.shields.io/badge/Folium-77AA99?style=for-the-badge&logo=leaflet&logoColor=white)

---

## 🚀 Key Features

* **Supply Node Ingestion:** Mapping and categorizing 10 major food spots in Oachira town limits.
* **Demand Node Simulation:** Real-time generation of customer coordinate clusters representing orders.
* **Spatial Routing Engine:** Built mathematical coordinate routing using the **Haversine Formula** to compute exact delivery distances and ETAs.
* **Swiggy AI Batching Algorithm:** Implemented a greedy clustering mechanism that groups concurrent orders within a $1.5\text{ km}$ radius into multi-drop single trips.

---

## 📊 Operational Impact & Results

By deploying the **Order Batching Optimization Algorithm**, the delivery logistics system achieved significant operational efficiency inside the Oachira grid:

* **Initial Rider Demand (Without Batching):** 5 Riders (1 dedicated rider per order)
* **Optimized Rider Demand (With Swiggy AI):** **3 Riders** (Through intelligent multi-drop pooling)
* **Fleet Reduction:** **40% efficiency boost** in rider resource utilization.
* **Sustainability Benefit:** Reduced total fleet distance traveled, cutting down fuel consumption and carbon footprint.

---

## 📈 System Architecture & Workflow

Below is the conceptual framework showing how the spatial data flows from dataset ingestion to the final optimized dispatch report:

http://googleusercontent.com/image_generation_content/0

---

