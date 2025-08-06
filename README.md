# 🧮 Smart Discount Allocation Engine

This Node.js CLI tool fairly allocates a site-level discount "kitty" (e.g., ₹10,000) among sales agents based on weighted performance metrics such as:
- Performance score
- Seniority
- Target achievement
- Active client count

---

## 🚀 Features

- 📊 Data-driven and explainable allocation
- 🧠 Composite scoring based on normalized metrics
- 📈 Supports min/max thresholds per agent
- 🧪 Includes 3 unit-tested scenarios
- 📤 Output saved as JSON

---

## 🧠 Thought Process

Sales agents contribute in different ways. To fairly allocate discounts:
1. Normalize all agent metrics to a [0, 1] range
2. Apply weighted scoring (e.g., 40% performance, 30% target, etc.)
3. Allocate total kitty proportionally based on scores
4. Clamp allocations to configured min/max values
5. Adjust for rounding to ensure full amount is distributed

Justifications are generated based on each agent's relative score.

---

## 📥 Input Format

```json
{
  "siteKitty": 10000,
  "minPerAgent": 500,
  "maxPerAgent": 7000,
  "salesAgents": [
    {
      "id": "A1",
      "performanceScore": 90,
      "seniorityMonths": 18,
      "targetAchievedPercent": 85,
      "activeClients": 12
    },
    {
      "id": "A2",
      "performanceScore": 70,
      "seniorityMonths": 6,
      "targetAchievedPercent": 60,
      "activeClients": 8
    }
  ]
}
