## Cloris Lin

I’m an algorithm engineer working on **industrial computer vision and machine calibration**. I develop algorithms that map image measurements to machine coordinates, then test how accurately the equipment reaches its target.

I work with C++, C#, MATLAB and Python. I’m also exploring GPU performance for LLM inference.

### [AutoML · Prediction Graph](https://github.com/cloris-lin/automl_webapp)

<a href="https://github.com/cloris-lin/automl_webapp#try-one-investigation"><img align="right" width="400" src="./prediction-graph.png" alt="The random forest missed six parts. The highlighted path leads to aluminum part 582."></a>

**Would you run 13 extra inspections to catch 5 missed cases?**

I added an interactive graph to a Streamlit AutoML app. You can trace a prediction to a single row, then use DuckDB to compare thresholds without retraining the model.

On 120 synthetic test parts, lowering the review threshold from 50% to 30% cut **misses from 6 to 1**. **False alarms rose from 7 to 15**.

[Trace part #582](https://github.com/cloris-lin/automl_webapp#try-one-investigation) · [Source code](https://github.com/cloris-lin/automl_webapp) · [CI results](https://github.com/cloris-lin/automl_webapp/actions/workflows/ci.yml)

<br clear="right">
