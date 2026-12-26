# European Electricity Price Forecasting with epftoolbox

**Guguloth Sai Poojith**

B.Tech in Mechanical Engineering, IIT Madras | Class of 2027

[LinkedIn](https://www.linkedin.com/in/sai-poojith-58901a29a/) | [GitHub](https://github.com/poojithh) | [Email](mailto:me23b106@smail.iitm.ac.in)

[Case study](#case-study) | [Market data](#market-data) | [Model evaluation](#model-evaluation) | [Setup](#setup) | [Citation](#citation)

## Case study

**Which forecast would I trust for tomorrow’s evening peak in the German electricity market?**

In flight dynamics and machining research, I’ve learned to look closely at where a model makes its largest errors. That habit shapes how I approach electricity markets. A model can predict most hours accurately and still miss the few hours that matter most to a power trader.

I’m using this case study to explore how I would compare electricity price forecasts with [epftoolbox](https://github.com/jeslago/epftoolbox), an open source Python library for day-ahead electricity price forecasting. My focus is the choice of benchmark, the timing of forecast errors and how to communicate those errors in a market brief.

### Why the timing of an error matters

Consider four hypothetical delivery hours in Germany. All prices are in euros per megawatt hour.

| Delivery hour | Actual price | Forecast A | Forecast B |
|:---|---:|---:|---:|
| 16:00 | 60 | 60 | 65 |
| 17:00 | 70 | 70 | 75 |
| 18:00 | 120 | 100 | 115 |
| 19:00 | 90 | 90 | 85 |
| **Mean absolute error** | | **5** | **5** |

Both forecasts have the same mean absolute error. Forecast A gets three prices exactly right but underestimates the peak by €20/MWh. Forecast B misses every price by €5/MWh and captures most of the peak.

**My market brief**

> Both forecasts scored €5/MWh on average. For the 18:00 delivery hour, Forecast B came €15/MWh closer to the actual price. I would check whether that advantage persists across other high demand evenings before relying on it for the next auction.

The example illustrates a reporting decision. Forecasts A and B are hypothetical and do not represent measured performance from either library model.

<details>
<summary><strong>Reproduce the example in Python</strong></summary>

```python
from statistics import mean

actual = [60, 70, 120, 90]
forecasts = {"A": [60, 70, 100, 90], "B": [65, 75, 115, 85]}
peak = actual.index(max(actual))

for name, prices in forecasts.items():
    errors = [abs(y - p) for y, p in zip(actual, prices)]
    print(f"{name} | MAE {mean(errors):.2f} | Peak error {errors[peak]:.2f}")
```

The example identifies the peak after prices are known. For a prospective evaluation, I would define the evening hours before comparing the models.

</details>

## Market data

The library provides six years of historical data for each of five day-ahead electricity markets. Each dataset includes prices and two additional input series. I would start with Germany, then repeat the comparison in France and Belgium to see whether the pattern holds across markets.

| Dataset | Market | Role in the comparison |
|:---|:---|:---|
| EPEX-DE | Germany | Primary study of evening price errors |
| EPEX-FR | France | Comparison with a neighbouring market |
| EPEX-BE | Belgium | Additional check across continental Europe |
| Nord Pool | Nordic market | Comparison outside the EPEX markets |
| PJM | United States | Benchmark outside Europe |

## Model evaluation

### Forecasts to compare

| Approach | How it works | Question it answers |
|:---|:---|:---|
| Weekly persistence | Use the price from the same hour one week earlier | How well does a simple weekly pattern perform? |
| LEAR | Fit an autoregressive model with LASSO regularisation | How much can a linear model learn from price history and additional inputs? |
| Deep neural network | Learn nonlinear relationships across the input features | Does additional model complexity improve forecasts during difficult hours? |

Weekly persistence is my proposed baseline. The library supplies LEAR and the deep neural network, along with existing forecasts that allow comparisons without retraining both models.

### How I would test the models

**Keep the comparison fair**

Use the same delivery hours for every forecast. Move the evaluation window forward in time and restrict each model to information available before the relevant auction. Check timestamps around daylight saving changes before matching hourly records.

**Report errors by delivery period**

Report mean absolute error (MAE) in €/MWh across all hours and separately for a predefined evening window. Include the number of hours evaluated and the average signed error to show whether forecasts tend to understate or overstate prices.

**Check whether the difference persists**

Use mean absolute scaled error (MASE) for comparisons across markets. Interpret symmetric mean absolute percentage error (sMAPE) cautiously around zero prices. Use the Diebold–Mariano and Giacomini–White tests available in epftoolbox to assess differences in predictive performance.

**Explain the largest misses**

For the largest errors, compare the forecast inputs with the information available at auction time. I would highlight one plausible explanation, the evidence behind it and what remains uncertain. A lower forecast error alone does not establish trading profitability.

## Setup

**Python | pandas | NumPy | scikit-learn | statsmodels | TensorFlow | Keras | Hyperopt**

The following commands use Conda and Python 3.10, following the original project’s example. Run them in Anaconda Prompt or a terminal configured for Conda.

```bash
git clone https://github.com/jeslago/epftoolbox.git
cd epftoolbox
conda create --name epftoolbox python=3.10 -y
conda activate epftoolbox
python -m pip install .
```

Check that the active environment can import the library.

```bash
python -c "import epftoolbox; print(epftoolbox.__file__)"
```

Start with the [example scripts](https://github.com/jeslago/epftoolbox/tree/master/examples) and [library documentation](https://epftoolbox.readthedocs.io/en/latest/). If TensorFlow installation fails, check its [installation guide](https://www.tensorflow.org/install/pip) for platform and Python compatibility. For library issues, see the [upstream issue tracker](https://github.com/jeslago/epftoolbox/issues).

## Citation

The forecasting library, datasets and reference forecasts come from the [original epftoolbox project](https://github.com/jeslago/epftoolbox), distributed under the [GNU Affero General Public License v3.0](https://www.gnu.org/licenses/agpl-3.0.html). The worked example and evaluation plan are part of this portfolio case study.

Jesús Lago, Grzegorz Marcjasz, Bart De Schutter and Rafał Weron (2021). [Forecasting day-ahead electricity prices: A review of state-of-the-art algorithms, best practices and an open-access benchmark](https://doi.org/10.1016/j.apenergy.2021.116983). *Applied Energy*, 293, 116983.

<details>
<summary><strong>BibTeX citation</strong></summary>

```bibtex
@article{epftoolbox,
  title = {Forecasting day-ahead electricity prices: A review of state-of-the-art algorithms, best practices and an open-access benchmark},
  author = {Lago, Jesús and Marcjasz, Grzegorz and {De Schutter}, Bart and Weron, Rafał},
  journal = {Applied Energy},
  volume = {293},
  pages = {116983},
  year = {2021},
  doi = {10.1016/j.apenergy.2021.116983}
}
```

</details>