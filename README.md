<div align="center">
  <h1>📡 DBSCAN Density-Based Clustering Analysis</h1>
  <p><b>Exploring non-linear clusters, noise detection, and epsilon selection with DBSCAN and k-distance plots in Python.</b></p>
</div>

---

### 📌 Overview
Applies **DBSCAN** (`sklearn.cluster.DBSCAN`) to both synthetic non-linear `make_moons` data (`n_samples=200`, `noise=0.08`) and scaled neural spike features (`Cortex_X_mm`, `Cortex_Y_mm`, `Spike_Voltage_uV`, `Firing_Rate_Hz`) using `StandardScaler` and `NearestNeighbors` `k`-distance plots.

### ✨ Key Features
- **Core, Border & Noise Classification:** Separates dense core points, reachable border points, and outlier noise (`label = -1`) without requiring a preset cluster count.
- **Epsilon (`eps`) Sensitivity:** Compares clustering behavior across `eps` values (`0.05`, `0.1`, `0.12`, `0.5` with `min_samples=5`).
- **k-Distance Elbow Diagnostics:** Uses `NearestNeighbors` to plot sorted neighbor distances and guide `eps` selection (`k=5` and `k=8` on standardized features).

### 🛠️ Tech Stack
- **Language & Libraries:** Python, NumPy, Pandas, Matplotlib, Seaborn, Scikit-Learn, Jupyter / Google Colab
