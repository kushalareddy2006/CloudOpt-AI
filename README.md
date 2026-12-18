# CloudOpt AI | Forecasting Azure VM demand

How much CPU capacity can a cloud operator release without leaving workloads short? This three-person academic project at Amrita Vishwa Vidyapeetham uses Apache Spark to process 360 million CPU observations from 36 parts of the Microsoft Azure 2019 VM trace.

## Results from the team report

| Experiment | Result | Interpretation |
| --- | --- | --- |
| Random Forest, 30 minutes ahead | 2.0951 percentage points MAE | Mean absolute CPU utilization error over 435,087 chronological test examples |
| Calibrated LightGBM | 0.7500 F1 | Detection of rare high-CPU events |
| CPU rightsizing simulation | 38.34% less reserved capacity | Served 99.9968% of nominal demand under the simulation assumptions |

A historical percentile baseline achieved comparable nominal service. The simulation does not establish production cost savings.

## Reading the notebooks

1. Start with 01–03 for validation, Spark preprocessing and exploratory analysis.
2. Review F0–F7 for the data foundation and capacity checks. The two F0 files represent related preparation workflows.
3. Read M01 for demand forecasts and M03–M04 for overload classification.
4. Review M09, M10 and M12 for allocation, rightsizing and historical replay.

## Environment and scope

This is a selection of research notebooks. Use Jupyter with Python, Java and compatible PySpark, NumPy, pandas, scikit-learn and LightGBM versions. Check individual imports for additional dependencies. Set the project and input paths in each configuration cell before running. Use a separate working directory for generated results.

The Azure trace, intermediate tables, trained models, prior experiment outputs and web application are excluded. Some notebooks resume from saved artifacts or depend on other experiments. Running these files alone will not reproduce every result. Stored cell outputs have been cleared.

## Web application

See [application setup and scope](APPLICATION.md) for the [V10 source archive](CloudOpt-V10-source.zip), including the FastAPI backend, React frontend and 33 notebooks.
