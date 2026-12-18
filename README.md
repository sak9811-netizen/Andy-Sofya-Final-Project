# Forecasting Beijing Air Pollution

Andy Zhu and Sofya Kurilina, Data Bootcamp final project (Fall 2026)

Every day at midnight, can we use the past week of data to forecast PM2.5 (fine-particle air pollution) for each of the next 24 hours, and use that forecast to decide whether to issue a heavy-pollution alert? We use the UCI Beijing Multi-Site Air Quality dataset (hourly data from 12 stations, March 2013 to February 2017) and score our forecasts at Dongsi, a central station.

The full write-up is in our [paper (PDF)](Beijing_PM25_Forecasting_Report.docx.pdf), and the code is in the [EDA notebook](01_eda_Andy_Sofya.ipynb) and the [modeling notebook](02_modeling_Andy_Sofya.ipynb).

## Why we chose this

Andy grew up in China and still has a lot of family there. Growing up, he saw how bad the smog could get, and it was one of the reasons he immigrated. The air in Beijing is much better now, but he wanted to use what he has learned in this course to see whether we could build a forecasting approach that isn't tied to China and could help other places that deal with heavy pollution. Sofya grew up in Almaty, Kazakhstan, where the air pollution and smog were pretty bad. She has been to Beijing and loves the city, so the project felt personal to both of us. Beijing's 2013 to 2017 data was a good place to start, because it covers years with severe smog episodes and comes with hourly weather data for every station.

## Main findings

- Weather matters more than model complexity. Without weather, every model from linear regression to an LSTM has about the same error (44.5 to 45.6 µg/m³). Knowing tomorrow's actual weather would cut it to 30.5.
- Our final model is a hybrid: half an attention model (trained with a weighted loss, city-wide inputs and 3 seeds) and half Holt-Winters. On the test year, its error on heavy-pollution days fell from 104 to 77 µg/m³, and it caught 46 of 55 heavy days for an alert, compared with 25 for the original model.
- Several ideas did not help: extra engineered features, Chinese holidays, 152 automatic tsfresh features and pretrained Chronos models from Hugging Face. The [paper](Beijing_PM25_Forecasting_Report.docx.pdf) explains why.
- We reproduced the averages in the paper behind the dataset to within 0.2 µg/m³.

[![Daily forecasts vs. actual PM2.5 in the test winter](figures/17_final_test_winter.png)](figures/17_final_test_winter.png)

*Test winter 2016-17: our final model (green) follows the December smog much more closely than the original model, while Linear C shows what a perfect weather forecast would add. Click the chart to open it full size.*

## What's in this repo

| File | What it is |
| :---- | :---- |
| [`Beijing_PM25_Forecasting_Report.pdf`](Beijing_PM25_Forecasting_Report.docx.pdf) | The paper: introduction, data, methods, results and conclusions (opens in the browser) |
| [`Beijing_PM25_Forecasting_Report.docx`](Beijing_PM25_Forecasting_Report.docx) | The same paper as a Word file |
| [`01_eda_Andy_Sofya.ipynb`](01_eda_Andy_Sofya.ipynb) | Exploratory data analysis and the paper replication |
| [`02_modeling_Andy_Sofya.ipynb`](02_modeling_Andy_Sofya.ipynb) | All the models, the improvements and the final test |
| [`figures/`](figures/) | The figures saved by the notebooks |

## How to run

1. Download the dataset zip from the [UCI page](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality). Don't unzip it.
2. Open a notebook in [Google Colab](https://colab.research.google.com) (File → Upload notebook). For the modeling notebook, a GPU runtime (T4) speeds up the Chronos models.
3. Run the first cell to install the packages, then choose Runtime → Restart session. A pip warning about gradio or diffusers is safe to ignore.
4. Run the remaining cells and upload the zip when asked.

Run the EDA notebook first if you want to follow the analysis in order. Each notebook also runs on its own. Neural network results can differ slightly between runs and between CPU and GPU.

## Data and references

- Chen, S. (2017). Beijing Multi-Site Air Quality [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5RK5G
- Zhang, S. et al. (2017). Cautionary tales on air-quality improvement in Beijing. Proceedings of the Royal Society A, 473(2205), 20170457. https://doi.org/10.1098/rspa.2017.0457
- Ansari, A. F. et al. (2024). Chronos: Learning the Language of Time Series. Transactions on Machine Learning Research. Models: https://huggingface.co/amazon

## Use of AI

AI was used to help fix code, solve errors and give feedback on our writing. We understand and can explain all of the code and the analysis in this repo.
