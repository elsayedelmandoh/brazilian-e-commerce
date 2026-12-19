# Brazilian_E-Commerce

Predicting whether a Brazilian e-commerce order ends with a satisfied customer, from the order's own numbers.

## Figure

![Correlation heatmap](docs/images/fig-brazil-orders-correlation-heatmap.png)

*The notebook's correlation heatmap for the order table: review score against arrival days -0.20 and shipping days -0.16, shipping against arrival 0.89.*

## What is here

| Path | What it is |
| --- | --- |
| `Datasets/` | The data the notebook reads |
| `Final_DS.ipynb` | The analysis and training notebook |
| `Models/KNN_2_june_3.pkl` | The saved KNN model |
| `app/app.py` | A Streamlit app that loads that model and predicts from three inputs |
| `2-Page-Summary-Special.docx`, `presentation.pdf`, `presentation.pptx` | The written summary and the presentation |

## Kaggle Notebook

Kaggle notebook: [olist-order-satisfaction-five-models](https://www.kaggle.com/code/elsayedelmandoh/olist-order-satisfaction-five-models) - the merged table rebuilt from the eight CSVs, the descriptive numbers, and five classifiers retrained on one split, all in a fresh Kaggle run.

Weights & Biases: [olist-order-satisfaction-five-models](https://forge.coreweave.com/wandb/elsayedelmandoh7/olist-order-satisfaction-five-models) - the logged run.

## The app

`app/app.py` loads `Models/KNN_2_june_3.pkl`, asks for a price, a freight value and a payment value, and predicts whether the customer is satisfied or not:

```bash
cd app
python -m streamlit run app.py
```

It expects the model path relative to the app folder (`../Models/KNN_2_june_3.pkl`), so run it from inside `app/`.

## Author

Developed by

* Elsayed Elmandoh - NLP/LLM Engineer - [elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
