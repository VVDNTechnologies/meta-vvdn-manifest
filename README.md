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

`default.xml` includes the current release manifest,
`releases/<soc>-som-vX.Y.Z.xml` (for example `releases/imx95-som-v1.0.0.xml`).

## Getting the source

```bash
repo init -u https://github.com/VVDNTechnologies/meta-vvdn-manifest.git \
          -b vvdn-imx-whinlatter -m default.xml
repo sync -j$(nproc)
```

To get a tagged release instead, for example v1.0.0:

```bash
repo init -u https://github.com/VVDNTechnologies/meta-vvdn-manifest.git \
          -b refs/tags/imx95-som-v1.0.0 -m default.xml
repo sync -j$(nproc)
```

Release tags are named `<soc>-som-vX.Y.Z` and pin every layer, so a
release always builds the same sources.
