# Blockchain Essentials

Companion code and notebooks for *Blockchain Essentials* by My T. Thai and Bhaskar Krishnamachari.

## Chapter 7 · Decentralized Finance

### 7.4 Implementing a Decentralized Exchange as a State Machine

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bkrishnamachari/blockchain-essentials/blob/main/defi/Blockchain-Essentials-7.4.ipynb)

[View the notebook and saved results on GitHub](defi/Blockchain-Essentials-7.4.ipynb)

Open the notebook in Colab and choose **Runtime → Run all**. To work locally, open the notebook in Jupyter with Python 3 and Matplotlib. No external datasets, wallets or network connections are required for the calculations.

The notebook models a constant-product pool that retains the trading fee in its reserves. It checks both accepted and rejected swaps, then runs three experiments.

| Experiment | What to check |
| --- | --- |
| Trade size and depth | Compare the average price across pools containing 50, 100 and 500 ETH at the same initial reserve ratio. |
| Transaction ordering | Reverse two sales and compare each trader’s output. Bob receives 9,496.59 DAI when first and 7,884.60 DAI when second. |
| Fee accumulation | Track the reserve product over 100 alternating swaps. At a 0.3% fee, it grows by approximately 0.29873%. |

The simulation uses floating-point arithmetic and assumes exact token transfers. It omits gas charges and integer rounding. The change in reserve product alone does not measure investment return.
