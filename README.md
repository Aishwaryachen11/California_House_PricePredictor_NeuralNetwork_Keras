# Does a house price need a neural network?

I built a neural network to predict house prices across California. Then I raced it against a simpler method, and lost.

[**Open the notebook**](California_Housing_Dataset.ipynb)

Tested on 4,087 areas the models had never seen:

| Model | Average miss | R² |
|---|---|---|
| Linear regression | $54,002 | 0.59 |
| Neural network | $35,824 | 0.79 |
| **Gradient boosting, default settings** | **$31,782** | **0.83** |

For tables of numbers like this one, tree-based models are often hard to beat. Neural networks tend to shine on pictures, sound and text.

## How the network works

Three hidden layers (128, 64 and 32 neurons) in Keras. Dropout and L2 stop it memorizing, and training ends once it stops improving, which took 37 rounds.

![Training and validation loss fall together](Cali_housing_loss_plot.png)

## Run it

```bash
pip install -r requirements.txt
jupyter notebook
```

## What to keep in mind

- The prices are from the **1990 census**. Sadly, you can't buy a house in California for these now.
- Anything over $500,000 was recorded as $500,000, which affects 4.8% of areas. No model can predict what wasn't written down.
- I didn't spend long tuning any of the models. A better network could close the gap.

Data: [California housing](https://github.com/ageron/handson-ml2/tree/master/datasets/housing), from the 1990 US census.
