# Reservoir Porosity and Permeability from Well Logs

## What this project does
Traditional petrophysical interpretation requires a petrophysicist to manually pick cross-plot
transforms and zone the well. This project trains a 1D CNN on depth sequences of gamma ray,
bulk density, neutron porosity, and resistivity to infer porosity and log-permeability
at every depth simultaneously.

## Results
Porosity MAE = 0.013 fractional units. Log-permeability MAE = 0.19.
Model captures lithology changes and maintains physical consistency across depth.

## Tech stack
Python 3.10, TensorFlow 2.15, lasio, scikit-learn, Pandas, Matplotlib

## How to run
```
conda activate mlenv
pip install tensorflow lasio scikit-learn
python main.py
```

## Reading real LAS files
```python
import lasio
las = lasio.read('your_well.las')
df = las.df()
df.replace(-9999, float('nan'), inplace=True)  # fix missing values
```

## Real data source
Equinor Volve open-access dataset or FORCE 2020 wireline challenge.

## Dataset
5000 depth samples from Raymer-Hunt-Gardner density-porosity and Timur permeability equations.

## Author
Joshua Alagoa
