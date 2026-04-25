# V1 Sequence Learning Analysis

Analysis code for my Princeton senior thesis,
*Tracking Single V1 Neurons Across Days: Does Repeated Exposure to an
Ordered Movie Sequence Reshape Responses in Primary Visual Cortex?*
(Department of Neuroscience, advised by Prof. Michael Berry, April 2026).

The notebook tracks individual V1 neurons across two imaging sessions
(Day 0 and Day 4) in 12 mice and asks whether passive training on a
fixed natural-movie sequence reshapes the responses of those neurons.

## Data

Imaging sessions come from the **OpenScope Predictive Coding** project
on the Allen Brain Observatory two-photon platform. The dataset is
public under the Allen Institute's open-data license.

For each mouse, two NWB files are needed (Day 0 and Day 4). The
filenames are listed in `NWB_FILES` near the top of the notebook.
Download them from the Allen Institute portal and place them in a
`data/` directory next to the notebook:

```
.
├── SeniorThesis_clean.ipynb
├── data/
│   ├── sub-680787_ses-1285842466-acq-1285965152_ophys.nwb
│   ├── sub-680787_ses-1289031285-acq-1289155272_ophys.nwb
│   └── ...
└── figures/    (created automatically)
```

## Requirements

Python 3.12.7 with:

```
numpy
scipy
pandas
matplotlib
pynwb
statsmodels
```

Install with:

```
pip install numpy scipy pandas matplotlib pynwb statsmodels
```

## Run

Open `SeniorThesis_clean.ipynb` in Jupyter and run all cells. Figures
used in the thesis (`xcorr_example.png`, `neuron_examples.png`) are
written to `figures/`.

## Citation

If you use this code, please cite the thesis and the underlying Allen
Brain Observatory dataset (de Vries et al. 2020, Siegle et al. 2021).
