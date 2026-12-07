# RCAEval baseline environments

Isolated environments for the Family B baselines agreed with the chair (deviation entry 36): B1 multi-source BARO, B2 TraceRCA, B3 BARO (metrics only), B4 PDiagnose, B5 multi-source RCD; alternates CIRCA, then CausalRCA. They never share an environment with HELIOS.

| Image | Python | Methods | Dependencies |
|---|---|---|---|
| `helios-baselines-default:2fca61b` | 3.12 | `mmbaro`, `tracerca`, `baro`, `circa`, `causalrca` (PDiagnose needs an adapter, S4.8) | `constraints-default.txt` |
| `helios-baselines-rcd:2fca61b` | 3.8 | `mmrcd`, `rcd` | RCAEval's `requirements_rcd.lock` |

RCAEval is pinned at commit `2fca61b9730a69c21ef72411844735634dbb010f`; both base images are pinned by digest. Changing either, or the constraints file, needs a deviation entry.

```bash
docker build -f baselines/rcaeval/Dockerfile.default -t helios-baselines-default:2fca61b baselines/rcaeval
docker build -f baselines/rcaeval/Dockerfile.rcd -t helios-baselines-rcd:2fca61b baselines/rcaeval
```

Run with `--network none`. Never run a baseline on confirmatory pool data before tag `build-freeze`. Spike results and open items: `docs/tracking/s0_11_lead_time_register.md` §4.

## Pinned images and how to restore them (deviation entry 115)

A rebuild gets a new image ID, because build metadata enters it, and the frozen check (`helios/baselines/container.py`) refuses any image but the pinned one. The originals of 2026-10-24 were removed in a Docker cleanup on 2026-12-07; both images were rebuilt from these Dockerfiles and re-pinned under entry 115 (`build-freeze-6`).

| Image | Pinned ID | Installed packages |
|---|---|---|
| `helios-baselines-default:2fca61b` | `sha256:c177ebd908e230d69b479c773f98a7c0a4fa7bd6dcdbd440aa8dc86567b7a2fd` | `installed-default.txt` (176, identical to `constraints-default.txt`) |
| `helios-baselines-rcd:2fca61b` | `sha256:03107a3a2f90c801de294f6d5ed8f379b2a45dcc7fe97fb1a63a7ec1a305678d` | `installed-rcd.txt` (all of `requirements_rcd.lock`, plus Cython and seven unpinned dependencies) |

**Never prune these images.** `docker system prune -a` and `docker image prune -a` remove every image without a container, these included. Each image is kept as a `docker save` archive, outside the repository, in the dissertation backup folder `baseline_images_2026-12-07/` with `SHA256SUMS`. The archive's index digest equals the pinned ID, so loading it restores the exact image:

```bash
shasum -a 256 -c SHA256SUMS
docker load -i helios-baselines-default-2fca61b.tar
docker load -i helios-baselines-rcd-2fca61b.tar
docker image inspect --format '{{.Id}}' helios-baselines-default:2fca61b helios-baselines-rcd:2fca61b
```

Check both IDs before every campaign phase that runs baselines.
