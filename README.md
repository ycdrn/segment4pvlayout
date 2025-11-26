## Segment4PVLayout: Facade Segmentation for Solar Photovoltaic Suitability

[Ayca Duran](https://systems.arch.ethz.ch/ayca-duran), [Christoph Waibel](https://systems.arch.ethz.ch/christoph-waibel), [Bernd Bickel](https://berndbickel.com/about-me),  [Iro Armeni](https://ir0.github.io), [Arno Schlueter](https://systems.arch.ethz.ch/arno-schlueter)

[[ Paper ]](https://github.com/ycdrn/segment4pvlayout) – Tackling Climate Change with Machine Learning: Workshop at NeurIPS 2025

<img src="overview_image.png" alt="Preview" width="400">

## Table of Contents
1. [Abstract](#abstract)
2. [Setup Instructions](#setup-instructions)
3. [Citation](#citation)
4. [Acknowledgements](#acknowledgements)


## Abstract 

Building-integrated photovoltaic (BIPV) facades are a promising path to urban decarbonization, but automated tooling lags behind rooftop PV. We present a pipeline that integrates facade composition into PV suitability and layout generation. A SegFormer-B5 is fine-tuned on CMP Facades and semantic predictions are converted into PV masks and module grids with clearances and standard panel geometries. Applied to 373 facades from ten cities, installable potential is significantly lower than theoretical potential, offering more realistic guidance for urban energy planning.

This repository accompanies our NeurIPS Workshop paper, which proposes an automated pipeline that turns facade images into deployable building-integrated PV (BIPV) layouts and energy yield estimates. The workflow
1) segments facade elements using a fine-tuned SegFormer-B5,  
2) constructs PV-suitability masks with class-specific clearances, and  
3) fits module grids to generate practical panel layouts and capacity estimates, followed by annual energy yield via PVGIS.

## Setup Instructions

- `01_train_segformer_cmp_facades.ipynb` — Fine-tunes SegFormer-B5 on CMP Facades.  
- `02_infer_layout_energy.ipynb` — End-to-end inference: Segmentation, PV mask, panel layout, energy.  
- `inference/` — Contains the example `facades_inputs.csv` and sample input/output facades.  
- `environment.yml` — Conda environment. (Python: **3.11**, PyTorch: **2.5** (tested with CUDA **12.4**))

```bash
# Create and activate environment
conda env create -f environment.yml
conda activate segment4pvlayout
```

Fine-tuned SegFormer checkpoints are available on [Hugging Face](https://huggingface.co/aycaduran/cmp_segformer).

### Training (optional)

If you want to reproduce the segmentation model:

1. Open `01_train_segformer_cmp_facades.ipynb`.
2. Set paths to CMP Facades (and other datasets if used).
3. Run the notebook to train SegFormer-B5.  
   The notebook will save a `.pt` checkpoint (e.g. `segformer_b5_cmp_best.pt`).

You can then point the inference config to this checkpoint (see below).


### Running Inference on Your Facades

The inference workflow is implemented in `02_infer_layout_energy.ipynb`. It reads a simple CSV and produces:

- Per-facade metrics (`results.csv`)
- Binary masks (wall, PV-suitable, layout)
- Overlays and quicklook images with wall / PV mask / panel layout

#### 1. Prepare your CSV

Use the template in `inference/facades_inputs.csv`. The expected columns are:

**Required**

- `facade_id` (str or int): unique ID per facade  
- `image_path` (str): path to the facade image (relative or absolute)  
- `facade_width_m` (float): facade width in meters  
- `facade_height_m` (float): facade height in meters  

**Optional**

- `azimuth_deg` (float, default 180): facade azimuth (according to PVGIS)  
- `lat`, `lon` (floats): latitude and longitude for PVGIS  
- `Y_spec_opt` (float): override specific yield in kWh/kWp (if you don’t want to call PVGIS)

Example (minimal):

```csv
facade_id,image_path,facade_width_m,facade_height_m
bldg_001,./inference/imgs/bldg_001.jpg,12.5,18.0
bldg_002,./inference/imgs/bldg_002.jpg,10.0,15.0
```

You can copy `inference/facades_inputs.csv`, replace the rows with your own facades, and keep the same filename.

**Note**: The model expects orthorectified façade images. Non-rectified photos will give incorrect PV suitability masks and layouts.

#### 2. Point the config to your files

At the top of `02_infer_layout_energy.ipynb` there is a small config dataclass (`Cfg`). Adjust:

- `input_csv` — path to your CSV (e.g. `./inference/facades_inputs.csv`)  
- `out_dir` — where inference outputs will be written (e.g. `./inference/out_L`)  
- `trained_weights` — path to your fine-tuned SegFormer checkpoint (`.pt`), or leave it unset to use pretrained ADE20K weights.

You can also change the panel module type:

```python
selected_module: str = 'L'  # one of ["L", "Q", "M", "S"]
```

Each module type corresponds to a [commercial panel geometry (width, height, and STC power)](https://www.3s-solar.swiss/downloads-teraslate#systemeproduktes), and the notebook updates all PV layout parameters automatically based on your selection.


#### 3. Run the notebook

1. Open `02_infer_layout_energy.ipynb`.  
2. Run all cells.

For each facade listed in the CSV, the workflow performs:

1. SegFormer-based facade segmentation  
2. PV-suitability cleaning using meter-aware buffers around obstacles  
3. Largest-rectangle detection and module packing (portrait or landscape)  
4. Capacity calculation (kWp) and optional annual energy estimation via PVGIS or `Y_spec_opt`

All results are written into your configured `out_dir`, including:

- `results.csv` — areas, percentages, panel count, kWp, and optional kWh/year  
- `mask_wall/`, `mask_pv/`, `mask_layout/` — binary masks  
- `over_wall/`, `over_pv/`, `over_groups/`, `over_layout/` — visualization overlays  
- `quicklooks/` — combined image panels showing original, wall mask, PV mask, and layout

## Citation
If using our dataset/model, please cite us as follows:
```bibtex
@misc{duran2025facadesegmentationsolarphotovoltaic,
      title={Facade Segmentation for Solar Photovoltaic Suitability}, 
      author={Ayca Duran and Christoph Waibel and Bernd Bickel and Iro Armeni and Arno Schlueter},
      year={2025},
      eprint={2511.18882},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2511.18882}, 
}
```

## Acknowledgements

- [SegFormer](https://github.com/NVlabs/SegFormer)
- [CMP Facades](https://cmp.felk.cvut.cz/~tylecr1/facade/CMP_facade_DB_2013.pdf)
- [LSAA](https://github.com/ZPdesu/lsaa-dataset)
- [PVGIS](https://pvgis.com/en)
    

