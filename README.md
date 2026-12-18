# VVDN i.MX9 SOM BSP Manifest

`repo` manifests for the VVDN i.MX9 SOM Yocto BSP, based on the NXP i.MX Linux BSP.

## Supported SoMs

| SoM       | SoC     |
|-----------|---------|
| imx95-som | i.MX 95 |

## Branches

| Branch                | Yocto release    |
|-----------------------|------------------|
| `vvdn-imx-whinlatter` | 5.3 (whinlatter) |

Releases are tagged as `<soc>-som-vX.Y.Z` (for example `imx95-som-v1.0.0`).

## Getting the source

```bash
repo init -u https://github.com/VVDNTechnologies/meta-vvdn-manifest.git \
          -b refs/tags/imx95-som-vX.Y.Z -m releases/imx95-som-vX.Y.Z.xml
repo sync -j$(nproc)
```
