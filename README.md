# avd-kernel-ci

Builds the custom AOSP `common-android15-6.6` kernel (KernelSU-Next + SUSFS +
anti-emulator patches) from `tanishmeh/AVD_Rooted_Integrity` inside GitHub
Actions, so the build never needs Docker on the Mac.

## Run

```bash
gh workflow run build-kernel.yml -R bananamort/avd-kernel-ci \
  -f upstream_ref=2b9e1051cc6903522f0397b240d40c1c09f744a4
gh run watch -R bananamort/avd-kernel-ci
```

## Fetch the artifact

```bash
RUN=$(gh run list -R bananamort/avd-kernel-ci --workflow build-kernel.yml -L1 --json databaseId -q '.[0].databaseId')
gh run download "$RUN" -R bananamort/avd-kernel-ci -n kernel-image -D kernel-out
shasum -a 256 kernel-out/Image.gz
```

`Image.gz` is the compressed kernel; `Image.gz.sha256` is its hash. The file is
consumed by the AVD launcher via `-kernel`.

The workflow pins the upstream commit and uploads no secrets. The keybox and all
device data stay local.
