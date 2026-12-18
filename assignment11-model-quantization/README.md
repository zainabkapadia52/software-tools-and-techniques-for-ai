# Assignment 11: Model Quantization

Shrinking a trained sentiment classifier with quantization and measuring the trade-off in size, speed and accuracy.

1. **Data:** the SST-2 sentiment dataset (positive or negative sentences).
2. **Features:** sentence embeddings from `bert-base-uncased`.
3. **Model:** an MLP classifier trained for 10 epochs; the best checkpoint is saved as `checkpoint.pt`.
4. **Compression:** the model is compared in three forms:
   - **Original** FP32
   - **Dynamic INT8 quantization** (`torch.quantization.quantize_dynamic`)
   - **Half precision** (FP16)

The final table reports accuracy, storage size (MB) and inference time per sample for each form.

## Run it

```bash
pip install torch transformers datasets scikit-learn pandas matplotlib
jupyter notebook main.ipynb
```
