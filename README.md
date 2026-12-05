# Newspaper Seller's Simulation

**[Live Demo (Click Here)](https://newspaper-seller-simulation.vercel.app)**

## Overview
This project is a web-based Newspaper Seller's Simulation system developed as Assignment 4 for the Modeling and Simulation course at Future University in Egypt. It simulates daily newspaper purchasing and sales decisions with probabilistic newsday types (Good, Fair, and Poor) and demand distributions, generating probability distribution tables, a complete day-by-day simulation table, and summary performance statistics.

## Features
* **Configurable Simulation Settings:** Supports custom inputs for the number of simulation days, daily newspaper purchase quantity (in bundles of 10), purchase price, selling price, salvage value, and lost profit per newspaper.
* **Independent Probability Distributions:** Allows selecting "Equal" or "Different" probabilities independently for Newsday Types (Good, Fair, and Poor) and for Newspaper Demand across each newsday type.
* **Smart Input Validation:** Validates that purchase quantities and demand ranges are multiples of 10, ensures custom probability distributions sum to exactly 1 (100%), and automatically resets invalid input sections with floating alerts.
* **2-Digit Random Number Assignment:** Generates standard 2-digit random digit intervals (`01 - 00`) for newsday type and daily demand lookups.
* **Three Generated Tables:**
  1. Newsday Type Probability Distribution Table.
  2. Newspaper Demand Probability Distribution Table (Good, Fair, and Poor).
  3. Daily Simulation Table tracking day, random digits, type of newsday, demand, revenue from sales, lost profit from excess demand, salvage from sale of scrap, and daily profit with totals.
* **Simulation Statistics:** Calculates total simulation days, total revenue from sales, total cost of newspapers, total lost profit, total salvage value, total profit, and average daily profit.

## Technologies Used
* React.js
* React Bootstrap
* Vite

## How to Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/beshoy-nabil-107/newspaper-seller-simulation.git](https://github.com/beshoy-nabil-107/newspaper-seller-simulation.git)