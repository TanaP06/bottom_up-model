# Bottom-Up Financial Model (with Logistic Growth Assumptions)

This project is a Python-based bottom-up financial simulation that models B2B and B2C adoption, revenue, costs, and break-even timing for a SaaS-style product using a logistic (S-curve) growth model.

---

## What This Project Does

The model simulates:

- **Adoption Growth**
  - Logistic (sigmoid) growth over time
  - Market saturation behavior
  - Separate adoption curves for B2B clinics, B2B hospitals, and B2C users

- **Revenue Generation**
  - Recurring monthly subscription revenue (B2B & B2C)
  - One-time onboarding / setup fees for B2B customers
  - ARPU-based monetization for B2C users

- **Cost Structure**
  - Fixed monthly operational costs
  - Variable costs per clinic, hospital, and user
  - Bottom-up cost modeling driven by adoption volume

- **Profit & Break-Even Analysis**
  - Cumulative revenue and cost over time
  - Automatic detection of break-even month
  - Visualization of revenue vs. costs

---

## Tech Stack

- Python
- Matplotlib
