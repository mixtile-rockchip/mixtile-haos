# Mixtile HAOS

`mixtile-haos` is a thin overlay repository for building Home Assistant OS for Mixtile Edge 2.

## Layout

- `haos/`: upstream `home-assistant/operating-system` pinned to an exact release tag
- `external/`: Mixtile Edge 2 board support and patches
- `.github/major-targets.json`: the single source of truth for supported frozen release targets
- `.github/workflows/`: build, publish, and sync automation

## Branch model

- `main`: the stable line. Sync can update the pinned release within the current major version.
- `port/<version>`: temporary frozen-release or next-major adaptation branch. Validate new major versions here before merging.
- release tags: stable HAOS version tags such as `15.2`, `16.3`, and `17.1`

## Release policy

- only stable HAOS versions can be synced or published. RC builds produce validation artifacts only.
- support starts at `15.2`
- releases below `15.2` are no longer maintained or published
- frozen stable releases are `15.2`, `16.3`, and `17.1`

## Edge 2 on HAOS 19

Use the upstream downstream-board target with the Mixtile Buildroot external tree.
From a recursive checkout on a Linux host with rootful Docker and loop devices:

```sh
git submodule update --init --recursive
cd haos
BR2_EXTERNAL_EXTRA="$(realpath ../external)" ./scripts/enter.sh make mixtile_edge2
```

The disk image and RAUC bundle are in `haos/output/images/`. The default local
build generates a development signing key in `haos/`. Keep it private.

The [Linux device tree](external/board/mixtile/mixtile-edge2/dts/rockchip/rk3568-mixtile-edge2.dts)
is copied unchanged from [focalcrest-rockchip-yocto at f52fb62](https://github.com/mixtile-rockchip/focalcrest-rockchip-yocto/blob/f52fb62bb2390bf3bdbdec5f94a84d661b98f369/layers/meta-focalcrest/recipes-kernel/linux/linux-yocto/rk3568-mixtile-edge2.dts).
Buildroot imports it via `BR2_LINUX_KERNEL_CUSTOM_DTS_DIR`. U-Boot retains its
own minimal device tree and loads `rk3568-mixtile-edge2.dtb` from the boot partition.

To validate the 19.0 port with GitHub Actions:

```sh
gh workflow run build.yml --ref port/19.0 -f source_ref=port/19.0 -f publish_to_release=false
```

Download the validation artifact and run `sha256sum -c SHA256SUMS` in the
extracted directory. Use the `.img.xz` for a clean test installation. The RC
bundle uses a per-build development certificate. Existing installations may
reject it. This port keeps the default Supervisor update source.

## Workflows

- `Build Mixtile Edge 2`: uses the workflow at the selected ref and builds the resolved source commit in `source/`. HAOS versions before 19 use the original Buildroot commands.
- `Publish release`: tags a validated ref with the stable HAOS version, creates or updates the GitHub release, uploads assets, and deletes the matching `port/<version>` branch
- `Sync latest HAOS release`: updates `main` to a stable version within its current major line.
