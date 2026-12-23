## Cloris Lin

I’m an algorithm engineer working on **industrial computer vision and machine calibration**. I develop algorithms that map image measurements to machine coordinates, then test how accurately the equipment reaches its target.

I work with C++, C#, MATLAB and Python. I’m also exploring GPU performance for LLM inference.

### [AutoML · Prediction Graph](https://github.com/cloris-lin/automl_webapp)

<a href="https://github.com/cloris-lin/automl_webapp#try-one-investigation"><img align="right" width="400" src="./prediction-graph.png" alt="The random forest missed six parts. The highlighted path leads to aluminum part 582."></a>

**Would you run 13 extra inspections to catch 5 missed cases?**

I rebuilt [Youssef Chafiqui’s original Streamlit AutoML app](https://github.com/cloris-lin/automl_webapp/blob/a328560151d8cc4d111b3d802262be1bc3fbfa03/main.py) and added an interactive prediction graph. DuckDB compares thresholds on the same predictions without retraining.

On one synthetic test set of 120 parts, lowering the review threshold from 50% to 30% cut **misses from 6 to 1**. **False alarms rose from 7 to 15**.

[Trace part #582](https://github.com/cloris-lin/automl_webapp#try-one-investigation) · [30-split check](https://github.com/cloris-lin/automl_webapp#sensitivity-to-the-split) · [CI results](https://github.com/cloris-lin/automl_webapp/actions/workflows/ci.yml)

<br clear="right">
