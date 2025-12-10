---
title: "FishID – Home"
layout: default
---

<link rel="stylesheet" href="assets/css/style.css">

# FishID – Home

## The Problem

Florida saltwater fishing regulations are complex and can be difficult to navigate. With over 100 regulated species, each with different size limits, bag limits, and seasonal restrictions, it's easy for anglers to make mistakes. Many fish species look similar, especially when viewed from different angles or in different lighting conditions, making accurate identification challenging.

**Real-world consequences:**
- Unintentional violations due to misidentification
- Conservation concerns when protected species are caught
- Confusion for new anglers trying to learn the rules
- Time wasted looking up regulations while on the water

## Motivation

FishID aims to solve these problems by combining computer vision with regulation data:

1. **Compliance** - Help anglers follow regulations correctly
2. **Conservation** - Protect vulnerable species through accurate identification
3. **Education** - Assist new anglers in learning species and rules
4. **Convenience** - Quick access to relevant regulations on mobile devices

## How FishID Works

FishID follows a simple "Photo → Model → Rules" workflow:

```
[Fish Photo] → [AlexNet Classifier] → [Species Name] → [Regulation Lookup] → [Rules Display]
```

![FishID Workflow](assets/img/photo-model-rules.png)

*Placeholder: Add your workflow diagram here (e.g., assets/img/photo-model-rules.png)*

### Step 1: Photo Input
User uploads or takes a photo of a fish.

### Step 2: Model Classification
AlexNet processes the image and predicts the fish species.

### Step 3: Rules Display
The system looks up regulations for the identified species and displays:
- Minimum size limits
- Bag limits
- Seasonal restrictions
- Any special notes

## Regulation Data Source

**Important Notice:** All regulation information in this project is based on the official Florida Fish and Wildlife Conservation Commission (FWC) recreational saltwater regulations.

The sample data provided in this project is for **demonstration purposes only** and does not represent complete or current regulations. Regulations change frequently, and different areas may have different rules.

**Always verify current regulations at the official source:**  
🔗 [FWC Recreational Saltwater Regulations](https://myfwc.com/fishing/saltwater/recreational/)

## Next Steps

- Learn about the [technical approach](approach.md) using AlexNet
- View [results and visualizations](results.md) from model training

