# OD_Image_Continual_PNN

**Phase 2 item `ProgressiveNeuralNetworks` - S-verification (works + converges on simple data) on FashionLetters36**

Part of the Physical AI Spider Grid (PAI-SG) Phase 2 series of the Statera Working Group. This repository is at the **S level**: one setting, no tuning, seed 777 (other seeds where listed). It shows that the method runs and converges on the controlled data named above; it is not a benchmark, and differences smaller than the seed spread below are not evidence. The detailed verification (D) is added later.

## Status

| item | function (Taxonomy v0.8) | learning paradigm | evidence_level | S verdict (seed 777) | value |
|---|---|---|---|---|---|
| ProgressiveNeuralNetworks | M01 perception.detection | supervised (continual) | from_scratch | pass | 0.281 mean over 12 seeds (range 0.227 - 0.365) |

## Method

Column 1 = frozen stage-A model; column 2 = new ResNet-18 trunk with lateral 1x1 adapters from every column-1 stage, trained on the letters. Old-class heat maps come from column 1, so they cannot be forgotten.

Paper: Rusu et al., Progressive Neural Networks (arXiv:1606.04671)

## Results (FL36 test, 1,024 images)

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| p2x_pnn_v2 | 777 | pass | mAP50_FL36_36cls | 0.240 | 12.893 -> 1.466 | 0.78 | map50_old=0.435, map50_new=0.165, forgetting=-0.000, sec_per_epoch=138.500, peak_vram_gb=1.230 |
| p2x_pnn_s778 | 778 | pass | mAP50_FL36_36cls | 0.231 | 15.318 -> 1.440 | 0.79 | map50_old=0.391, map50_new=0.170, forgetting=-0.000, sec_per_epoch=139.500, peak_vram_gb=1.230 |
| p2x_pnn_s779 | 779 | pass | mAP50_FL36_36cls | 0.242 | 13.982 -> 1.436 | 0.79 | map50_old=0.367, map50_new=0.194, forgetting=-0.000, sec_per_epoch=139.500, peak_vram_gb=1.230 |
| p2x_pnn_s780 | 780 | pass | mAP50_FL36_36cls | 0.255 | 13.781 -> 1.441 | 0.79 | map50_old=0.433, map50_new=0.186, forgetting=0.001, sec_per_epoch=139.900, peak_vram_gb=1.230 |
| p2x_pnn_s781 | 781 | pass | mAP50_FL36_36cls | 0.356 | 13.847 -> 1.344 | 0.78 | map50_old=0.434, map50_new=0.326, forgetting=-0.000, sec_per_epoch=137.600, peak_vram_gb=1.230 |
| p2x_pnn_s782 | 782 | pass | mAP50_FL36_36cls | 0.347 | 13.134 -> 1.336 | 0.78 | map50_old=0.483, map50_new=0.295, forgetting=0.000, sec_per_epoch=137.700, peak_vram_gb=1.230 |
| p2x_pnn_s783 | 783 | pass | mAP50_FL36_36cls | 0.227 | 14.355 -> 1.451 | 0.78 | map50_old=0.358, map50_new=0.177, forgetting=-0.000, sec_per_epoch=137.700, peak_vram_gb=1.230 |
| p2x_pnn_s784 | 784 | pass | mAP50_FL36_36cls | 0.298 | 14.910 -> 1.376 | 0.78 | map50_old=0.411, map50_new=0.255, forgetting=0.002, sec_per_epoch=137.800, peak_vram_gb=1.230 |
| p2x_pnn_s785 | 785 | pass | mAP50_FL36_36cls | 0.254 | 14.302 -> 1.433 | 0.79 | map50_old=0.387, map50_new=0.203, forgetting=0.000, sec_per_epoch=139.600, peak_vram_gb=1.230 |
| p2x_pnn_s786 | 786 | pass | mAP50_FL36_36cls | 0.267 | 13.741 -> 1.412 | 0.79 | map50_old=0.439, map50_new=0.201, forgetting=0.001, sec_per_epoch=139.000, peak_vram_gb=1.230 |
| p2x_pnn_s787 | 787 | pass | mAP50_FL36_36cls | 0.292 | 14.397 -> 1.403 | 0.77 | map50_old=0.354, map50_new=0.268, forgetting=0.001, sec_per_epoch=136.700, peak_vram_gb=1.230 |
| p2x_pnn_s788 | 788 | pass | mAP50_FL36_36cls | 0.365 | 13.067 -> 1.318 | 0.78 | map50_old=0.437, map50_new=0.337, forgetting=0.000, sec_per_epoch=138.200, peak_vram_gb=1.230 |

Reference - stage A (Fashion 0-9):

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| cl_a_fashion | 777 | pass | mAP50_old10 | 0.435 | 36.068 -> 1.084 | 0.55 | map50_old=0.435, sec_per_epoch=97.400, peak_vram_gb=0.840 |
| cl_a_fashion_s778 | 778 | pass | mAP50_old10 | 0.392 | 37.831 -> 1.067 | 0.54 | map50_old=0.392, sec_per_epoch=97.000, peak_vram_gb=0.840 |
| cl_a_fashion_s779 | 779 | pass | mAP50_old10 | 0.366 | 35.419 -> 1.127 | 0.54 | map50_old=0.366, sec_per_epoch=95.900, peak_vram_gb=0.840 |
| cl_a_fashion_s780 | 780 | pass | mAP50_old10 | 0.434 | 35.049 -> 1.124 | 0.57 | map50_old=0.434, sec_per_epoch=102.000, peak_vram_gb=0.840 |
| cl_a_fashion_s781 | 781 | pass | mAP50_old10 | 0.434 | 36.920 -> 1.065 | 0.56 | map50_old=0.434, sec_per_epoch=100.800, peak_vram_gb=0.840 |
| cl_a_fashion_s782 | 782 | pass | mAP50_old10 | 0.483 | 35.902 -> 1.088 | 0.56 | map50_old=0.483, sec_per_epoch=100.700, peak_vram_gb=0.840 |
| cl_a_fashion_s783 | 783 | pass | mAP50_old10 | 0.358 | 35.815 -> 1.126 | 0.56 | map50_old=0.358, sec_per_epoch=100.700, peak_vram_gb=0.840 |
| cl_a_fashion_s784 | 784 | pass | mAP50_old10 | 0.413 | 43.076 -> 1.077 | 0.56 | map50_old=0.413, sec_per_epoch=100.200, peak_vram_gb=0.840 |
| cl_a_fashion_s785 | 785 | pass | mAP50_old10 | 0.387 | 37.894 -> 1.078 | 0.57 | map50_old=0.387, sec_per_epoch=102.100, peak_vram_gb=0.840 |
| cl_a_fashion_s786 | 786 | pass | mAP50_old10 | 0.440 | 38.362 -> 1.075 | 0.57 | map50_old=0.440, sec_per_epoch=101.800, peak_vram_gb=0.840 |
| cl_a_fashion_s787 | 787 | pass | mAP50_old10 | 0.355 | 35.035 -> 1.128 | 0.57 | map50_old=0.355, sec_per_epoch=101.900, peak_vram_gb=0.840 |
| cl_a_fashion_s788 | 788 | pass | mAP50_old10 | 0.437 | 37.342 -> 1.069 | 0.57 | map50_old=0.437, sec_per_epoch=101.400, peak_vram_gb=0.840 |

Reference - plain fine-tuning:

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| cl_b_ft | 777 | pass | mAP50_FL36_36cls | 0.444 | 2.451 -> 0.912 | 0.56 | map50_old=0.000, map50_new=0.615, forgetting=0.435, sec_per_epoch=99.100, peak_vram_gb=0.840 |
| cl_b_ft_s778 | 778 | pass | mAP50_FL36_36cls | 0.464 | 2.405 -> 0.888 | 0.55 | map50_old=0.000, map50_new=0.643, forgetting=0.392, sec_per_epoch=97.100, peak_vram_gb=0.840 |
| cl_b_ft_s779 | 779 | pass | mAP50_FL36_36cls | 0.444 | 2.369 -> 0.941 | 0.55 | map50_old=0.000, map50_new=0.615, forgetting=0.366, sec_per_epoch=97.100, peak_vram_gb=0.840 |
| cl_b_ft_s780 | 780 | pass | mAP50_FL36_36cls | 0.470 | 2.276 -> 0.918 | 0.58 | map50_old=0.000, map50_new=0.651, forgetting=0.434, sec_per_epoch=102.400, peak_vram_gb=0.840 |
| cl_b_ft_s781 | 781 | pass | mAP50_FL36_36cls | 0.438 | 2.378 -> 0.933 | 0.57 | map50_old=0.000, map50_new=0.607, forgetting=0.434, sec_per_epoch=101.000, peak_vram_gb=0.840 |
| cl_b_ft_s782 | 782 | pass | mAP50_FL36_36cls | 0.460 | 2.446 -> 0.866 | 0.57 | map50_old=0.000, map50_new=0.637, forgetting=0.483, sec_per_epoch=101.200, peak_vram_gb=0.840 |
| cl_b_ft_s783 | 783 | pass | mAP50_FL36_36cls | 0.445 | 2.374 -> 0.919 | 0.57 | map50_old=0.000, map50_new=0.616, forgetting=0.358, sec_per_epoch=100.700, peak_vram_gb=0.840 |
| cl_b_ft_s784 | 784 | pass | mAP50_FL36_36cls | 0.464 | 2.356 -> 0.897 | 0.57 | map50_old=0.000, map50_new=0.642, forgetting=0.413, sec_per_epoch=100.700, peak_vram_gb=0.840 |
| cl_b_ft_s785 | 785 | pass | mAP50_FL36_36cls | 0.446 | 2.300 -> 0.907 | 0.58 | map50_old=0.000, map50_new=0.617, forgetting=0.387, sec_per_epoch=102.400, peak_vram_gb=0.840 |
| cl_b_ft_s786 | 786 | pass | mAP50_FL36_36cls | 0.415 | 2.352 -> 0.904 | 0.57 | map50_old=0.000, map50_new=0.575, forgetting=0.440, sec_per_epoch=101.900, peak_vram_gb=0.840 |
| cl_b_ft_s787 | 787 | pass | mAP50_FL36_36cls | 0.447 | 2.328 -> 0.930 | 0.58 | map50_old=0.000, map50_new=0.619, forgetting=0.355, sec_per_epoch=102.500, peak_vram_gb=0.840 |
| cl_b_ft_s788 | 788 | pass | mAP50_FL36_36cls | 0.379 | 2.334 -> 1.005 | 0.57 | map50_old=0.000, map50_new=0.525, forgetting=0.437, sec_per_epoch=101.700, peak_vram_gb=0.840 |

S verdict rule: completed; training loss of the last 10 % of the steps <= 0.8 x the first 10 % (1.05 for a fine-tune that starts from a converged model, 0.95-1.0 for adaptation); value >= the job's minimum (stored in `results/<run>/result.json`). `loss.jsonl` holds every step.

## Weights (Release v1.0)

| file | run | SHA-256 |
|---|---|---|
| p2x_pnn_v2_model.pth | p2x_pnn_v2 | `bab59248be4799706e771778c4012234f1ee0186896eb68bf7a4f5128d665c2e` |

## Reproduce

```bash
git clone https://github.com/Statera-Workshop/OD_Image_1-Stage_CenterNet od_repo && git -C od_repo checkout f323948   # FL36 generator + detector code
export P2_ROOT=$PWD/p2 P2_OD_REPO=$PWD/od_repo   # FL36: generate with od_repo/data_processing_fl36.py into $P2_ROOT/datasets
cd code && python data_prep.py fl36c && python data_prep.py semseg   # derived FL36-C / FL36_SemSeg
python p2_extra.py --method pnn --name p2x_pnn_v2 --epochs 20 --lr 0.0001 --init $P2_ROOT/results/cl_a_fashion/model.pth
```

Environment of the results: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4, torchvision 0.20.1. Detector, data, loss, post-processing and mAP50 come unchanged from Statera-Workshop/OD_Image_1-Stage_CenterNet (commit f323948); `code/` adds only the method and the per-step loss log.

## Limitations

- S level: one seed per row, no hyper-parameter search, short schedules (CenterNet 30 epochs; official 140).
- The data are small and controlled; nothing here is a robot, Jetson or driving-stack result.
- Laptop GPU numbers (time, memory) are for reference only.
