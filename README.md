# Eternity II (BOINC) GPU tasks on Linux with an AMD card and Mesa

*Deutsch: [README.de.md](README.de.md)*

How to get the AMD GPU app of [Eternity II](https://boinc.eternityathome.org/eternity/) running on Linux when only Mesa's OpenCL driver (Rusticl) is installed.

## Problem

BOINC detects the GPU and the server sends GPU tasks (`eternity_gpu_…`, plan class `opencl_e2_amd…`), but each one stops after up to two minutes with:

```
terminate called after throwing an instance of 'std::runtime_error'
  what():  bwgpu: GPU 0 does not exist; this runtime has 0 (no substitution)
```

## Cause

The app only accepts the OpenCL platform **"AMD Accelerated Parallel Processing"**, which is AMD's own driver from ROCm. Mesa's platform is called "rusticl", so the app finds no GPU. It first builds tables on the CPU, which is why the task runs for a while before it fails.

Pointing the app at Rusticl does not help: its GPU program does not compile there (tested with Mesa 26.1).

## Solution

Add AMD's OpenCL driver for the BOINC service only. The desktop and all other programs stay on Mesa. The kernel's normal `amdgpu` driver is enough, no DKMS module is needed.

### 1. Download and unpack

AMD has no ROCm 7.2.3 packages for Debian 13, so this uses the ones for Ubuntu 24.04 without adding a package source. [config/get-rocm-opencl.sh](config/get-rocm-opencl.sh) downloads five packages (about 60 MB) from AMD, checks their SHA256 sums and unpacks them. Run it in an empty folder:

```sh
mkdir rocm && cd rocm
bash /path/to/get-rocm-opencl.sh
```

There are no automatic updates for these files.

### 2. Install for BOINC only

```sh
sudo cp -a --no-preserve=ownership root/opt/rocm-7.2.3 /opt/
sudo mkdir -p /etc/boinc-client/opencl-vendors
echo /opt/rocm-7.2.3/lib/libamdocl64.so | sudo tee /etc/boinc-client/opencl-vendors/amdocl64.icd
```

### 3. Check that BOINC's user sees the card

The user `boinc` must be in the `render` group (`sudo usermod -aG render boinc`), otherwise it cannot open `/dev/kfd` and no device is listed.

```sh
sudo -u boinc env LD_LIBRARY_PATH=/opt/rocm-7.2.3/lib ROCR_VISIBLE_DEVICES=0 \
  OCL_ICD_VENDORS=/etc/boinc-client/opencl-vendors clinfo -l
```

Expected:

```
Platform #0: AMD Accelerated Parallel Processing
 `-- Device #0: gfx1200
```

`ROCR_VISIBLE_DEVICES=0` hides the integrated GPU of Ryzen 7000/9000 processors. If the wrong GPU is listed, use another number, here and in the next step.

### 4. Switch the service over

Copy [config/40-amd-opencl.conf](config/40-amd-opencl.conf) and restart BOINC:

```sh
sudo mkdir -p /etc/systemd/system/boinc-client.service.d
sudo cp 40-amd-opencl.conf /etc/systemd/system/boinc-client.service.d/
sudo systemctl daemon-reload
sudo systemctl restart boinc-client
```

The event log should now show AMD's driver, for example:

```
OpenCL: AMD/ATI GPU 0: AMD Radeon Graphics (driver version 3581.0 (HSA1.1,LC), device version OpenCL 2.0, …)
```

## Good to know

- The switch affects the OpenCL tasks of **all** BOINC projects on the machine. Moo! Wrapper even got faster here, see [moo-wrapper-rdna4-linux](https://github.com/toczler/moo-wrapper-rdna4-linux).
- To undo it, delete `40-amd-opencl.conf`, then run `daemon-reload` and restart BOINC.

## Result

With this setup the first GPU task (`eternity_cf_zddeep_…_s1_k128`, app v3.16) ran from start to finish on the RX 9060 XT:
79 minutes wall time, exit status 0, uploaded and reported. Before the change every GPU task failed within the first two minutes.

## Tested setup

- Debian 13 (trixie), kernel 7.3, BOINC client 8.2.13
- AMD Radeon RX 9060 XT (`gfx1200`, RDNA4)
- ROCm OpenCL 7.2.3, driver 3581.0
- Eternity II app 3.16, `opencl_e2_amd1048576_lin_m1y316`

## Notes

Unofficial community guide, not affiliated with Eternity II, BOINC or AMD. AMD's packages and the Eternity II app are **not** included. By **Toczler**, with AI assistance (Claude). License: [MIT](LICENSE) (applies to the files in this repository only).
