# FishID – AlexNet for Florida Saltwater Fish

## About

FishID is a machine learning project that uses AlexNet to classify fish species from photos and display relevant Florida saltwater fishing regulations. This project helps anglers identify fish and understand the rules that apply to their catch.

## The Problem

Florida saltwater fishing regulations can be complex and confusing, with different size limits, bag limits, and seasonal restrictions for various species. Many fish look similar, making identification difficult for both new and experienced anglers. This can lead to unintentional violations and conservation concerns.

## The Solution

FishID uses deep learning (AlexNet) to classify fish from photos, then matches the identified species with relevant regulations from the Florida Fish and Wildlife Conservation Commission (FWC).

## Regulation Data Source

**Important:** All regulation information in this project is based on the official FWC recreational saltwater regulations. The sample data provided is for demonstration purposes only.

**Always check the official source for current regulations:**  
👉 [FWC Recreational Saltwater Regulations](https://myfwc.com/fishing/saltwater/recreational/)

## Project Pages

- **[Home](index.md)** - Problem, motivation, and overview
- **[Technical Approach](approach.md)** - AlexNet architecture and training details
- **[Results](results.md)** - Visualizations, accuracy metrics, and takeaways

## Project Structure

```
FISHID/
├── README.md
├── index.md
├── approach.md
├── results.md
├── data/
│   └── fwc_sample_regs.csv
└── assets/
    ├── img/
    └── css/
        └── style.css
```

## License

This is a class project for educational purposes.

