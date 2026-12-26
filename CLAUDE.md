# Nano-SMCL

Semantic Monte Carlo localisation on a nano-UAV with floor plans (ICRA 2024, arXiv 2310.12536).
Firmware in C for a GAP9 processor (`code/smcl_yolo_fused/gap9`) and a Crazyflie app
(`code/smcl_yolo_fused/crazyflie`); a small YOLO detector in `model/`.

## Architecture

- `gap9/MCL_utils.c`: particle filter: motion model, ToF beam-end model on the distance transform
  (`compute_weights`), semantic ray model (`compute_weights_semantic`), single-core `resample`.
- `gap9/smcl.c`: live loop (`run_from_sensors`), offline mode (`test_sequential_from_file`, needs
  `RUN_FROM_FILE` and `odom.h`, `scan.h`, `sem_q.h`), eight-core versions of the filter steps.
- `gap9/data/map.h`, `edt.h`: 302 x 371 cells of 0.05 m; bit 0 = free, bit k+1 = object class k.
- `gap9/inc/MCL_config.h`: all parameters. `gap9/model.c`, `weights_tensors/`: detector for the GAP9 Autotiler.
- `model/best.onnx`: detector, input 256 x 256; class names are stored in `best.pt`.

The original build (`make run all`) needs the GAP9 SDK from GreenWaves, which is not public.
The recordings S1-S10 of the paper are not in the repository.

## Docker (PC, no SDK)

    docker build -t nano-smcl .
    docker run --rm nano-smcl
    docker run --rm -e VARIANTS="single focal multi_r multi multi_free" nano-smcl

- `docker/host/`: stand-in headers for PMSIS, gap_lib and the Autotiler, and `host_main.c`, which runs
  the authors' offline function; the eight cluster cores are threads.
- `docker/build_host.sh`: compiles copies of the authors' sources; variants are described there.
- `docker/simulate_flights.py`: synthetic flights on the authors' floor plan.
- `docker/detect.py`: detector on `gap9/Input_1.bin`. `docker/run_demo.py`: everything, with the result line.
