# AVT-VSR-2

This repository contains the dataset all the data related to the paper "Can We Rely On Visual Quality Models When Assessing Video Super-Resolution Methods? Two Subjective Datasets and a Cross-Dataset Benchmark"

[[Github]](https://github.com/Telecommunication-Telemedia-Assessment/AVT-VSR-2) [[HuggingFace]](https://huggingface.co/datasets/benjaminherb/AVT-VSR-2)

You can find the related AVT-VSR-1 / AVT-VQDB-UHD-1-VSR dataset [here](https://github.com/Telecommunication-Telemedia-Assessment/AVT-VQDB-UHD-1-VSR).

## Dataset

The subjective and metric results are organized in the following way:

- The `./metrics/` directory contains all raw outputs from the evaluated quality metrics, stored as `.json` files.
- The file `subjective.json` holds the subjective scores collected from the user study.
- An aggregated version of all results is available in `dataset.json` for easier access and analysis.

The corresponding video files are provided as lossless transcodes:
| Directory | Size | Videos | Description |
|---|---|---|---|
| **Reference** | ~2 GB | 12 | _Original pristine 1080p source videos used for full-reference quality models_ |
| **Degraded** | ~350 MB | 36 | _Downscaled 270p and encoded (AV1) inputs for the upscalers_ |
| **Upscaled** | ~37 GB | 300 | _Processed 1080p video sequences shown to and rated by participants (including sources)_ |


The files can also be loaded from [HuggingFace](https://huggingface.co/datasets/benjaminherb/AVT-VSR-2):
```
from datasets import load_dataset
dataset = load_dataset("benjaminherb/AVT-VSR-2")
```
## Citation

Please cite the following paper if you use the data provided in this repository.

```
@inproceedings{herb_avtvsr2_2026,
    title     = {Can We Rely On Visual Quality Models When Assessing Video Super-Resolution Methods? Two Subjective Datasets and a Cross-Dataset Benchmark},
    author    = {Benjamin Herb and Steve Göring and Alexander Raake and Rakesh Rao Ramachandra Rao},
    note      = {To appear}
}
```
