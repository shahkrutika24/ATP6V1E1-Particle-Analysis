# ATP6V1E1-Particle-Analysis

This is the finalized, high-detail protocol. It combines your specific workflow with the scientific justification required for a biotechnology lab report. This is designed to be copy-pasted directly into your assignment or repository.

---

## **Comprehensive Protocol: Automated Punctate Analysis of ATP6V1E1**

### **Phase 1: Raw Data Processing & Pre-processing**
**1. Channel Isolation (Mechanical Necessity)** * **Action:** Open the `.tif` hyperstack. Navigate to `Image > Color > Split Channels`.  
* **Reason:** Fluorescent images often capture multiple wavelengths (e.g., Green for protein, Blue for Nuclei). To quantify the **ATP6V1E1** protein specifically, you must isolate its specific channel to prevent the software from counting the cell nuclei or background noise as particles.

**2. Bit-Depth Standardization** * **Action:** Select the target channel window. Navigate to `Image > Type > 8-bit`.  
* **Reason:** Automated thresholding math in ImageJ/Fiji is designed for 8-bit images (values 0–255). Converting from 16-bit to 8-bit simplifies the histogram, making it possible for the computer to distinguish between "Signal" and "Background."

**3. Background Subtraction (Flat-Field Correction)** * **Action:** `Process > Subtract Background`. Set **Rolling Ball Radius to 50.0 pixels**. Ensure "Light Background" is **unchecked**.  
* **Reason:** Microscopy images often have "vignetting" or uneven background haze. The "Rolling Ball" algorithm creates a local background map and subtracts it from the image. Using the **50-pixel radius** (as per assignment standards) ensures you remove the general haze while preserving the tiny, high-frequency signal of the vesicles.  


---

### **Phase 2: Segmentation & Binary Transformation**
**4. Global Thresholding (The "Masking" Step)** * **Action:** `Image > Adjust > Threshold`. Set the method to **Default**. Adjust the sliders until the tiny vesicles are highlighted in **Red**, then click **Apply**.  
* **Reason:** This converts the grayscale image into a **Binary Mask** (1s and 0s). By setting the threshold manually, you are defining the "cutoff" point where a pixel is considered part of a protein cluster. 

**5. Morphological Separation (The Watershed Algorithm)** * **Action:** `Process > Binary > Watershed`.  
* **Reason:** In high-confluency cells, protein vesicles often overlap. The **Watershed** algorithm treats the binary spots as "basins" and looks for the narrowest point (the "neck") between two touching spots to draw a 1-pixel separation line. This is the mechanical necessity that allowed you to reach a high precision count of ~2,001.  


**6. Scientific Deviation: Skipping "Fill Holes"** * **Reason:** Your protocol correctly skipped `Process > Binary > Fill Holes`. For solid punctate structures like ATP6V1E1, there are no internal "holes" to fill. Applying this step to tiny dots can cause them to expand and merge, which would have artificially lowered your count and ruined the resolution.

---

### **Phase 3: Quantitative Analysis**
**7. Setting Measurement Parameters** * **Action:** `Analyze > Set Measurements`. Check: **Area, Perimeter, Shape Descriptors (Circularity), and Feret's Diameter**.  
* **Reason:** * **Area/Perimeter:** Quantifies the physical size of the vesicle.
    * **Circularity:** Helps identify if the protein is forming round vesicles ($1.0$) or elongated filaments ($<0.5$).
    * **Feret’s Diameter:** Measures the "maximum caliper distance," which is the standard for reporting particle size in biotechnology.

**8. Particle Quantification (Execution)** * **Action:** `Analyze > Analyze Particles`.  
    * **Size: 0–Infinity:** You used this range to ensure a **comprehensive census** of every detected protein signal, from the tiniest cluster to the largest aggregate.
    * **Circularity: 0.00–1.00:** This inclusive setting was chosen because vesicles in a living cell are dynamic; they are not always perfect circles. This allowed you to capture the full morphological variety of the ATP6V1E1 protein.
    * **Check:** "Display Results," "Summarize," and "Exclude on Edges" (to ensure partial particles at the image border don't skew the average area).

---

### **Phase 4: Data Visualization & Export**
**9. Flattening & Calibration** * **Action:** `Image > Overlay > Flatten`. Then `Analyze > Tools > Scale Bar`.  
* **Reason:** Flattening "burns" the count ID and outlines into the pixels so the image can be viewed in any standard photo viewer. The scale bar ($10$ or $20$ µm) provides the essential spatial context for the viewer to understand the size of the vesicles relative to the cell.

**10. Final Data Export** * **Action:** Save the **Results Table** and **Summary** as `.csv` files. Save the flattened image as a **TIFF**.  
* **Reason:** CSV files are the standard format for importing your biotechnology data into Excel or Python for further statistical analysis (e.g., calculating the Mean $\pm$ SD of the vesicle sizes).

---

**Summary of Results:**
* **Final Particle Count:** ~2,001 clusters.
* **Methodology:** Automated segmentation via 8-bit Thresholding and Watershed Separation.

