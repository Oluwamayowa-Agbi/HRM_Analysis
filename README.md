# High-Resolution Melting (HRM) Digital Analytical Core
## Facility: GeneLab Bioscience | Molecular Assays Development

![Pipeline Workflow Diagram](banner_hrm.png)

### 📉 Overview
This analytical module processes digitized raw data streams generated from chemical High-Resolution Melting (HRM) thermocycler hardware platforms. It provides automated normalization, melting-temperature ($T_m$) extraction, derivative calculation, and cluster classification algorithms to automate genotyping calls.

### 🚀 Key Pipeline Features
* **Raw Metric Normalization:** Programmatic correction of background fluorescence using pre-melt and post-melt baseline parameters.
* **Derivative Calculation Framework:** Calculates negative derivative functions ($-dF/dT$) to locate accurate structural melting peaks ($T_m$).
* **Cluster Genotyping Calls:** Automates wild-type, heterozygous, and homozygous variant assignment using statistical trace evaluation.

### 🛠️ Core Tool Stack
* **Analysis Core:** Python 3 (`pandas`, `numpy`, `scipy`)
* **Visual Export Engine:** Interactive Data Dashboards