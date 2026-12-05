# CGM Signal Denoising & 30-Minute Hyperglycemia Spike Prediction

An exploratory biomedical signal-processing and machine learning pipeline designed for continuous glucose monitoring (CGM) data. This pilot demonstrates automated sensor artifact filtering, temporal feature extraction, and early glycemic spike prediction (30-minute horizon).

## Pipeline Overview
1. **Physiological Time-Series Simulation:** Models 7-day 5-minute interval CGM streams incorporating circadian baseline fluctuations, postprandial glucose excursions, Gaussian sensor noise, and motion/compression artifacts.
2. **Signal Conditioning:** Applies a 2nd-order **Savitzky-Golay filter** (`window_length=11`) to suppress high-frequency noise and transient sensor dropouts while preserving true glycemic peak morphology.
3. **Feature Engineering:** Extracts clinically relevant temporal features:
   - Filtered glucose concentration ($mg/dL$)
   - 15-minute and 30-minute glucose rate of change ($\Delta G / \Delta t$)
   - 1-hour rolling mean and standard deviation (glycemic variability)
4. **Predictive Modeling:** Trains a **Random Forest Classifier** on the first 5 days and evaluates on the held-out 2-day window to forecast hyperglycemic events ($>180\text{ mg/dL}$) 30 minutes ahead.

## Results
![CGM Denoising and Spike Prediction](cgm_slide_plot.png)

- **Signal Quality:** Effectively removes transient sensor spikes without introducing phase lag.
- **Prediction Horizon:** 30 minutes (6 sampling steps ahead).

## How to Run
```bash
pip install -r requirements.txt
python cgm_spike_prediction.py
