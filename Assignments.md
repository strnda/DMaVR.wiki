# **Assignment: Hydrological Data Analysis with `data.table`**  
**Course:** Advanced R Programming  

## **Objective**  
Students will analyze precipitation-runoff relationships and snowmelt dynamics using `data.table`. The tasks focus on **hydrological year calculations, water balance components, and runoff-snowmelt interactions**.

---

## **Part 1: Hydrological Years and Catchment Selection**  

### **Task 1: Assigning Hydrological Years**  
💡 *Why?*  
Hydrological years better represent seasonal processes like snow accumulation and melt.  

📌 **Steps:**  
1. Create a new column `HYR`:  
   - If `MNTH` is **October, November, or December**, set `HYR = YR + 1`.  
   - Otherwise, keep `HYR = YR`.  
2. Verify that `HYR` correctly shifts fall months to the next year.  

---

### **Task 2: Compute Overall Runoff Coefficients per Catchment**  
💡 *Why?*  
The **runoff coefficient (RC)** represents the fraction of precipitation that appears as runoff.  

📌 **Steps:**  
1. Group the dataset by `ID` (catchment ID).  
2. Compute **total precipitation (`PRCP`)** and **total observed runoff (`OBS_RUN`)** over the entire dataset.  
3. Compute **runoff coefficient** as:  
   ```math
   RC = \frac{\sum \text{OBS_RUN}}{\sum \text{PRCP}}
   ```  
4. Store this in a new dataset with columns `ID` and `RC`.  

---

### **Task 3: Classify Catchments Based on Runoff Coefficients**  
💡 *Why?*  
Classifying catchments helps select a diverse set for further analysis.  

📌 **Steps:**  
1. Use `quantile(RC, probs = seq(0, 1, 0.2))` to find **cut points** for the five groups.  
2. Assign catchments to **one of five runoff coefficient classes** using `cut()`:  
   ```r
   dta[, RC_class := cut(RC, breaks = quantile(RC, probs = seq(0, 1, 0.2)), 
                         labels = c("Very Low", "Low", "Moderate", "High", "Very High"), 
                         include.lowest = TRUE)]
   ```  
3. Randomly **select one catchment from each group**:  
   ```r
   selected_catchments <- dta[, .SD[sample(.N, 1)], by = RC_class]
   ```  
4. Verify that the selection **spans the full range of runoff coefficients**.  

---

## **Part 2: Water Balance and Snowmelt Contribution to Runoff**  

### **Task 4: Compute Monthly and Annual Water Balance for Selected Catchments**  
💡 *Why?*  
Understanding water balance helps determine when a catchment is in **surplus** (P > PET) or **deficit** (P < PET).  

📌 **Steps:**  
1. **Filter the dataset** to include only the 5 selected catchments.  
2. Group the data by `HYR`, `ID`, and `MNTH` to compute:  
   - **Mean monthly precipitation (`PRCP`)**  
   - **Mean monthly potential evapotranspiration (`PET`)**  
   - **Mean monthly observed runoff (`OBS_RUN`)**  
3. Compute **total annual values** for `PRCP`, `PET`, and `OBS_RUN`.  
4. Calculate the **monthly and annual water balance**:  
   ```math
   WB = P - PET
   ```  
5. Identify months where **WB < 0**, indicating **potential water deficit**.  

---

### **Task 5: Snowmelt Contribution to Runoff**  
💡 *Why?*  
In snow-dominated catchments, spring runoff is driven by **SWE loss** rather than direct precipitation.  

📌 **Steps:**  
1. Compute the **mean monthly SWE** per catchment and hydrological year.  
2. Identify the **maximum SWE within each hydrological year**.  
3. Compute **snowmelt rate**:  
   ```math
   \text{Snowmelt} = \text{Max SWE} - \text{SWE in the following months}
   ```  
4. Merge the **monthly mean observed runoff (`OBS_RUN`)** from Task 4 with the **snowmelt estimates**.  
5. Compute the **correlation between snowmelt and observed runoff** for spring months (`March-May`):  
   ```r
   cor_snowmelt_runoff <- cor(dta[MNTH %in% c(3, 4, 5)], use = "complete.obs")
   ```  
6. Interpret the results:  
   - Does higher snowmelt correlate with increased runoff?  
   - Are there catchments where the relationship is weaker? Why?  

---

## **Expected Outputs**  
At the end of this assignment, students should produce the following outputs:

1. **A dataset with hydrological years (`HYR`) assigned correctly.**
2. **A table of overall runoff coefficients (`RC`) for each catchment.**
3. **A classified dataset with catchments assigned to one of five runoff coefficient categories.**
4. **A selection of five catchments, one from each runoff coefficient category.**
5. **Monthly and annual water balance calculations (`PRCP`, `PET`, `OBS_RUN`, and `WB`).**
6. **Snowmelt estimates per catchment and hydrological year.**
7. **A correlation analysis between snowmelt and observed runoff for spring months (`March-May`).**
8. **A brief interpretation of the correlation results.**