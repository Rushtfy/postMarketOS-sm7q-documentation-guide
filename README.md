# postmarketOS on the Samsung Galaxy A72 (samsung-a72q)
## A complete from-scratch guide: mainline Linux 6.10, GPU, Wi-Fi, Bluetooth, audio stack, and full USB OTG host mode

This guide documents, start to finish, how to bring a Samsung Galaxy A72 (SM-A725F,
codename **a72q**, Snapdragon 720G / **SM7125**) from stock Android to a working
postmarketOS installation running a mainline-based **6.10 kernel** with:

- Hardware-accelerated graphics (Adreno 618 via freedreno/msm)
- Working display panel (S6E3FC3 AMOLED) and touchscreen (STMFTS FTS5CU56A)
- Wi-Fi (WCN3990 / ath10k_snoc), Bluetooth, USB networking
- Battery monitoring and charging (SiliconMitus SM5714)
- **Full USB OTG host mode** — a capability this port never had before, requiring
  a custom charger-driver patch (VBUS boost) and a previously undocumented
  MUIC data-path switch
- The full ~100 GB of internal storage
- Desktop Java applications, including Minecraft Java Edition, via Flatpak

It is written so that every command is explained: what it does, why it is needed,
and what its output should look like. Dead ends and one-off debugging sessions
from the original porting work are condensed into **Appendix A (Failure modes and
diagnostics)** — read it when something on the main path behaves differently for
you, because it almost certainly did for us too.

> **Provenance.** This device had a postmarketOS port by map220v that was dropped
> from official pmaports (removal commit `6716574b85`). This guide revives that
> work on the modern toolchain: map220v's `a72q-6.10` kernel branch, a community
> pmaports fork for the SM7125 SoC, and a set of new patches developed during
> this project (SM5714 OTG boost, MUIC routing, Bluetooth fixes, kernel config
> repairs).

---

## Chapter 0 — What you need, and what to expect

### Hardware

| Item | Notes |
|---|---|
| Samsung Galaxy A72 (SM-A725F) | The 4G Snapdragon model. The 5G A72 is a different SoC and is **not** covered. |
| A Linux PC | This guide assumes Ubuntu; any distro with `pipx`, `git`, and `heimdall` works. Called "the laptop" throughout. |
| USB-C cable | Data-capable. Charge-only cables are a classic trap — verify yours does data on another device first. |
| Unlocked bootloader | Required. Unlock via Download Mode (long-press Vol Up in Download Mode → confirm). **This wipes the device.** |
| (Optional) USB OTG adapter + peripherals | For the OTG chapters. A powered hub is *not* required — that is the point of the boost patch. |

### Software versions used

| Component | Version | Why it matters |
|---|---|---|
| pmbootstrap | 3.10.x (git) | The pmaports fork requires pmbootstrap 3.x semantics (work-folder version 8). |
| pmaports | `sm7125-mainline` GitHub fork, branch `master` (checked out as `main`) | Official pmaports has the SM7125 *kernel* package but **no Samsung SM7125 device packages**. The fork carries the SoC ecosystem (soc-qcom-sm7125, UCM configs, the miatoll reference device). |
| Kernel source | `map220v/sm7125-mainline`, branch **`a72q-6.10`** | The **only** kernel tree containing the Samsung A72/A52 device trees (`sm7125-samsung-a72q.dts`, `sm7125-samsung-common.dtsi`). The org's newer 6.12/6.14 tags do *not* have them. |
| Samsung OSS kernel | SM-A725F source from opensource.samsung.com | Used as a **register-level reference** for the SM5714 charger/MUIC patches. Never compiled — only read. |
| Channel | `edge`, **openrc** (systemd: never) | The fork has no systemd-edge package repository; the openrc path is the one that works. |

### The mental model

Four facts explain almost every problem you will hit:

1. **Firmware is device-locked.** The packaged 2022 firmware blobs are rejected by
   *your* phone's TrustZone (error `-22`). The fix is always the same: use the
   blobs from **your own phone's vendor partitions** (`modem`, `apnhlos`).
2. **6.10 wants monolithic `.mbn` firmware files.** Samsung ships firmware in
   split format (`.mdt` + `.b00…bNN`). The `pil-squasher` tool converts split →
   monolithic. You will use it repeatedly (adsp, cdsp, GPU zap shader).
3. **The SM5714 is three chips in one** (charger @ i2c `0x49`, fuel gauge @
   `0x71`, **MUIC** @ `0x25`). Mainline only drives the first two. USB OTG host
   mode fails without touching the third — the MUIC physically routes the USB
   D+/D− lines, and by default routes them *nowhere* unless its autodetection
   recognizes the attached device (host-mode accessories are not recognized).
4. **You are mixing a 2024-era pmaports snapshot with current binary packages.**
   Version-resolution conflicts, usr-merge path mismatches, and missing-package
   errors are all downstream of this. Each has a small fix, documented where it
   occurs.

### Expectations

- Budget several evenings. The kernel build takes minutes (with ccache), but the
  install → flash → first-boot-fix loop has real iteration in it.
- **Back up anything you care about on the phone.** The process wipes it, twice
  (bootloader unlock, then flashing).
- End state: a genuinely usable pocket Linux device. Known remaining issues are
  listed in Appendix B (shutdown sometimes hangs; a boot-time GPU error message
  that is cosmetic; BT chip can rarely wedge until a full power-off; audio via
  Bluetooth is the tested path).

---

## Chapter 1 — The laptop environment

Everything in this chapter happens on the Linux PC.

### 1.1 Install the tools

```bash
sudo apt install git heimdall-flash pipx android-sdk-libsparse-utils
pipx install git+https://gitlab.postmarketos.org/postmarketOS/pmbootstrap.git
pmbootstrap --version
```

**What and why:**
- `heimdall-flash` — the open-source Samsung Download Mode flasher. It speaks
  Odin's protocol; pmbootstrap drives it for you.
- `pipx install git+…` — installs the **current development pmbootstrap**
  (3.10.x at time of writing) into an isolated venv. Do not use your distro's
  packaged pmbootstrap; the fork's work-folder format needs 3.x.
- Expected output of `--version`: `pmbootstrap 3.10.x` or similar.

> **If you ever need the legacy toolchain** (e.g. to rebuild the old
> 5.19-era setup): `pipx install pmbootstrap==2.3.2` and a checkout of
> pmaports tag `v23.12`. The two toolchains cannot share a work directory.

### 1.2 Clone the pmaports fork

```bash
git clone https://github.com/sm7125-mainline/pmaports.git ~/pmaports-610
cd ~/pmaports-610
git remote add upstream https://gitlab.postmarketos.org/postmarketOS/pmaports.git
git fetch upstream
git checkout -b main origin/master
```

**What and why, line by line:**
- The fork is the community SM7125 tree. It contains `soc-qcom-sm7125`,
  `soc-qcom-sm7125-ucm` (audio UCM configs), the SM7125 kernel package, and a
  reference device (`device-xiaomi-miatoll`) to use as a template. Official
  pmaports has **none of the Samsung device bits**.
- `remote add upstream` + `fetch` — gives you the official tree for reference
  (`git show upstream/master:path/to/file`) without mixing histories. Useful
  constantly for "what does current pmaports do here?" questions.
- `checkout -b main origin/master` — pmbootstrap 3.x expects a branch named
  like an official channel; a local `main` tracking the fork's `master` keeps
  it happy.

> **Rule: never run `pmbootstrap pull`.** It would try to fast-forward your
> checkout against *official* pmaports and destroy the fork state. All the
> `WARNING: … consider 'pmbootstrap pull'` lines you will see during builds
> are the version-mixing described in Chapter 0 — expected, ignorable.

### 1.3 Clone the kernel

```bash
git clone https://github.com/map220v/sm7125-mainline.git ~/sm7125-kernel
cd ~/sm7125-kernel
git checkout a72q-6.10
```

`a72q-6.10` is a 6.10-based tree carrying `sm7125-samsung-a72q.dts`,
`sm7125-samsung-common.dtsi`, the S6E3FC3 panel driver, the FTS5CU56A
touchscreen variant, and the SM5714 charger/fuel-gauge drivers. Confirm you
have the right thing:

```bash
ls arch/arm64/boot/dts/qcom/ | grep samsung-a72q
# expected: sm7125-samsung-a72q.dts
```

### 1.4 (Reference only) Samsung's downstream kernel source

Download the SM-A725F kernel source from opensource.samsung.com and unpack it
to `~/samsung-a72-kernel`. You will never build it. It is the **register
documentation** for the SM5714 patches in Chapter 2 — every magic number in
this guide is traceable to a file in that tree, and if you deviate from this
guide you should trace yours the same way.

### 1.5 Initialize pmbootstrap

```bash
pmbootstrap config aports ~/pmaports-610
pmbootstrap init
```

At the prompts:
- **Work path**: a fresh directory, e.g. `/home/<you>/a72-610`. Never reuse a
  2.x work dir.
- **Channel**: `edge`
- **Vendor/device**: `samsung` / `a72q` — this will only be accepted **after**
  Chapter 3 creates the device package; on the first run pick anything (e.g.
  the miatoll) and re-run `pmbootstrap init` later, or create the device
  package first. The order in this guide (kernel → device package → init) is
  the one that avoids re-runs.
- **UI**: `plasma-mobile`
- **Init system**: **openrc**. The fork has no systemd package set on edge;
  choosing systemd fails at install time with unsolvable dependencies.

`pmbootstrap log` (or `tail -f ~/a72-610/log.txt`) is your window into every
failure from here on. Memorize it.

---

## Chapter 2 — The kernel

All work in `~/sm7125-kernel` on branch `a72q-6.10`, plus two files in the
pmaports fork. At the end of this chapter you have a bootable kernel package
with every patch this port needs.

### 2.1 Kernel configuration additions

The fork's kernel package builds with the config file at
`~/pmaports-610/device/testing/linux-postmarketos-qcom-sm7125/config-postmarketos-qcom-sm7125.aarch64`.
Edit it and set the following (change `=m`→`=y` where the option exists,
append the line where it doesn't):

```
CONFIG_DRM_PANEL_SAMSUNG_S6E3FC3=y
CONFIG_TOUCHSCREEN_STMFTS_FTS5CU56A=y
CONFIG_BATTERY_SM5714=y
CONFIG_CHARGER_SM5714=y
CONFIG_FW_LOADER_COMPRESS_ZSTD=y
CONFIG_CRYPTO_CMAC=y
CONFIG_CRYPTO_ECDH=y
CONFIG_CRYPTO_USER_API=y
CONFIG_CRYPTO_USER_API_HASH=y
CONFIG_CRYPTO_USER_API_SKCIPHER=y
```

**Why each group exists:**

| Options | Reason |
|---|---|
| panel / touchscreen / SM5714 battery+charger | A72 hardware drivers that exist on this branch but are not enabled in the fork's (Xiaomi-oriented) config. Without them: black screen, no touch, no battery status. |
| `FW_LOADER_COMPRESS_ZSTD` | Current `linux-firmware` ships files as `.zst`. Without this the kernel cannot load e.g. Bluetooth firmware `qca/apbtfw11.tlv.zst` and you must manually decompress (Appendix A.9). |
| the five `CRYPTO_*` as **built-ins** | The Bluetooth core needs cmac/ecdh and the userspace crypto API **at controller-registration time**, seconds into boot. As `=m` they race the BT driver and lose, and the controller silently never appears to bluetoothd (`btmgmt info` → "Index list with 0 items" while `hciconfig` shows the device UP). This exact failure cost us hours; see Appendix A.10. |

Also fix a typo in the fork that breaks config checking:

```bash
sed -i 's/x64_64/x86_64/' ~/pmaports-610/kconfigcheck.toml
```

### 2.2 Device tree patch 1 — USB role switching (OTG)

File: `arch/arm64/boot/dts/qcom/sm7125-samsung-common.dtsi`, the `&usb_1_dwc3`
node (around line 966). Change:

```
&usb_1_dwc3 {
	dr_mode = "peripheral";
	maximum-speed = "high-speed";
};
```

to:

```
&usb_1_dwc3 {
	dr_mode = "otg";
	usb-role-switch;
	role-switch-default-mode = "peripheral";
	maximum-speed = "high-speed";
};
```

**What this does:** the DWC3 USB controller starts in gadget mode (so USB
networking to your PC keeps working exactly as with `peripheral`), but can be
switched to host mode at runtime. On 6.10 this coexistence works; on 5.19 it
did not (host and gadget were mutually exclusive per boot — one of the reasons
this guide targets 6.10). The role switch is driven via debugfs
(`/sys/kernel/debug/usb/a600000.usb/mode`); the `/sys/class/usb_role` device
registers but exposes no `role` attribute on this kernel (half-probed — a
known rough edge, harmless because the debugfs path works).

### 2.3 Device tree patch 2 — a valid Bluetooth address

Same file, the `bluetooth` node (~line 932). The branch ships:

```
		local-bd-address = [ 22 00 00 00 5a ad ];
```

That byte string decodes (reversed) to `AD:5A:00:00:00:22` — the WCN399x ROM's
**default-address marker**. The kernel treats a controller with that address
as unconfigured and hides it from the Bluetooth management interface entirely.
Replace it with any valid locally-administered address, e.g.:

```
		local-bd-address = [ 13 71 da 7d 1a 00 ];
```

(bytes are the address `00:1A:7D:DA:71:13` in reverse order, per the DT
binding). Every A72 flashed from the unmodified branch has broken Bluetooth
for exactly this reason.

### 2.4 Kernel patch — SM5714 OTG VBUS boost

The phone must *supply* 5 V on its USB port to power OTG peripherals. The
SM5714 charger contains a boost converter for this; mainline's driver doesn't
expose it. This patch adds a sysfs switch, with every register value taken
verbatim from Samsung's downstream driver
(`drivers/battery/charger/sm5714_charger_oper.c`: `set_OP_MODE`, `set_BSTOUT`,
`set_OTG_CURRENT`).

Edit `drivers/power/supply/sm5714-charger.c`:

**(a)** After the existing `SM5714_CHG_REG_*` defines (~line 26), add:

```c
/* OTG boost — values from Samsung SM-A725F downstream driver
 * (sm5714_charger_oper.c: set_OP_MODE/set_BSTOUT/set_OTG_CURRENT) */
#define SM5714_CHG_REG_CNTL2              0x14
#define SM5714_CHG_REG_BSTCNTL1           0x23

#define SM5714_OP_MODE_MASK               0x0F
#define SM5714_OP_MODE_CHG_ON_VBUS        0x05
#define SM5714_OP_MODE_USB_OTG            0x07

#define SM5714_BSTOUT_MASK                0x0F
#define SM5714_BSTOUT_5100MV              0x06
#define SM5714_OTG_CURRENT_MASK           (0x3 << 6)
#define SM5714_OTG_CURRENT_900MA          (0x1 << 6)
```

**(b)** At top level, between two existing functions (after
`chg_set_topoff_current`, before `sm5714_charger_get_property`), add:

```c
static int sm5714_set_otg_boost(struct sm5714_charger *drv, bool enable)
{
	int ret;

	if (enable) {
		/* Samsung's OTG operating point: 5.1V boost, 900mA limit */
		ret = regmap_update_bits(drv->regmap, SM5714_CHG_REG_BSTCNTL1,
					 SM5714_BSTOUT_MASK | SM5714_OTG_CURRENT_MASK,
					 SM5714_BSTOUT_5100MV | SM5714_OTG_CURRENT_900MA);
		if (ret)
			return ret;
		return regmap_update_bits(drv->regmap, SM5714_CHG_REG_CNTL2,
					  SM5714_OP_MODE_MASK, SM5714_OP_MODE_USB_OTG);
	}
	return regmap_update_bits(drv->regmap, SM5714_CHG_REG_CNTL2,
				  SM5714_OP_MODE_MASK, SM5714_OP_MODE_CHG_ON_VBUS);
}

static ssize_t otg_vbus_show(struct device *dev,
			     struct device_attribute *attr, char *buf)
{
	struct sm5714_charger *drv = dev_get_drvdata(dev);
	unsigned int val;
	int ret;

	ret = regmap_read(drv->regmap, SM5714_CHG_REG_CNTL2, &val);
	if (ret)
		return ret;
	return sysfs_emit(buf, "%d\n",
			  (val & SM5714_OP_MODE_MASK) == SM5714_OP_MODE_USB_OTG);
}

static ssize_t otg_vbus_store(struct device *dev,
			      struct device_attribute *attr,
			      const char *buf, size_t count)
{
	struct sm5714_charger *drv = dev_get_drvdata(dev);
	bool enable;
	int ret;

	ret = kstrtobool(buf, &enable);
	if (ret)
		return ret;
	ret = sm5714_set_otg_boost(drv, enable);
	dev_info(dev, "OTG VBUS boost %s (%d)\n", enable ? "ON" : "OFF", ret);
	return ret ? ret : count;
}
static DEVICE_ATTR_RW(otg_vbus);
```

**(c)** In `sm5714_charger_probe()`, right after the
`drv->regmap = devm_regmap_init_i2c(…)` block and its error check, add:

```c
	dev_set_drvdata(dev, drv);
	error = device_create_file(dev, &dev_attr_otg_vbus);
	if (error)
		return dev_err_probe(dev, error, "Unable to create otg_vbus sysfs\n");
```

**How it works and why it's safe:** `CNTL2` bits [3:0] select the charger's
operating mode — `0x05` = normal charging from VBUS, `0x07` = boost 5 V *out*
(OTG). `BSTCNTL1` sets the boost output voltage (low nibble; `0x6` = 5.1 V)
and the OTG current limit (bits [7:6]; `0x1` = 900 mA). The 900 mA hardware
current limit is the overcurrent protection — it is Samsung's own production
OTG setting. Disable restores `CHG_ON_VBUS`, i.e. normal charging. The switch
appears at `/sys/bus/i2c/devices/4-0049/otg_vbus` (`4-0049` = i2c bus 4,
address 0x49 — the charger).

Commit your work:

```bash
cd ~/sm7125-kernel
git add -A && git commit -m "a72q 6.10: OTG role-switch DT, BT bd-address, SM5714 VBUS boost"
```

### 2.5 Point the kernel package at your tree, and build

The fork's `linux-postmarketos-qcom-sm7125` APKBUILD targets the org's kernel
(no Samsung DTS). Two adjustments in
`~/pmaports-610/device/testing/linux-postmarketos-qcom-sm7125/APKBUILD`:

1. Bump `pkgver` above the official binary repo's version (e.g. official
   serves `6.14.7` → set `pkgver=6.14.8`). apk resolves by version number;
   without the bump, `pmbootstrap install` silently replaces your kernel with
   the official binary — which has no A72 device tree, and the phone shows a
   black screen. (The kernel *inside* is still your 6.10 tree; only the
   package version string lies, and only to win the race.)

2. Build with your source tree overriding the APKBUILD's `source=`:

```bash
pmbootstrap build linux-postmarketos-qcom-sm7125 --src ~/sm7125-kernel --force --lax
```

- `--src` — rsyncs your local tree into the build instead of downloading the
  tarball. Your patches ride in automatically; no APKBUILD source edits.
- `--force` — rebuild even if a package of this version already exists.
- `--lax` — skip the strict kconfig policy check (the fork's config predates
  some current policies; without `--lax` the build refuses to start).

A successful build ends with the apk landing in
`~/a72-610/packages/edge/aarch64/`. Compile time is a few minutes with a warm
ccache. If it fails, `grep -B3 -A10 "error:" ~/a72-610/log.txt | tail -n 35`
finds the actual compiler error (Appendix A.1 for the common ones).

---

## Chapter 3 — The device and firmware packages

Two packages make `samsung-a72q` a real target: `device-samsung-a72q`
(deviceinfo + boot glue) and `firmware-samsung-a72q` (proprietary blobs).

### 3.1 Create `device-samsung-a72q`

```bash
mkdir -p ~/pmaports-610/device/testing/device-samsung-a72q
```

**File 1 — `deviceinfo`:**

```
# Reference: <https://postmarketos.org/deviceinfo>
# Please use double quotes only. You can source this file in shell
# scripts.

deviceinfo_format_version="0"
deviceinfo_name="Samsung Galaxy A72"
deviceinfo_manufacturer="Samsung"
deviceinfo_codename="samsung-a72q"
deviceinfo_year="2021"
deviceinfo_arch="aarch64"
deviceinfo_flash_kernel_on_update="true"

# Device related
deviceinfo_gpu_accelerated="true"
deviceinfo_chassis="handset"
deviceinfo_keyboard="false"
deviceinfo_external_storage="true"
deviceinfo_screen_width="1080"
deviceinfo_screen_height="2400"

# Kernel options
deviceinfo_dtb="qcom/sm7125-samsung-a72q"
deviceinfo_append_dtb="true"

# Bootloader related
deviceinfo_flash_method="heimdall-bootimg"
deviceinfo_kernel_cmdline="console=null"
deviceinfo_generate_bootimg="true"
deviceinfo_bootimg_qcdt="false"
deviceinfo_bootimg_dtb_second="false"
deviceinfo_flash_offset_base="0x00000000"
deviceinfo_flash_offset_kernel="0x00008000"
deviceinfo_flash_offset_ramdisk="0x02000000"
deviceinfo_flash_offset_second="0x00000000"
deviceinfo_flash_offset_tags="0x01e00000"
deviceinfo_flash_pagesize="4096"
deviceinfo_flash_heimdall_partition_kernel="BOOT"
deviceinfo_flash_heimdall_partition_rootfs="SUPER"
deviceinfo_flash_sparse="true"

# Required for devices using UFS as storage (instead of e.g. eMMC)
deviceinfo_rootfs_image_sector_size="4096"
```

**The load-bearing lines:**
- `deviceinfo_dtb` + `append_dtb` — boot-deploy appends the compiled
  `sm7125-samsung-a72q.dtb` to the kernel image, as Samsung's bootloader
  expects.
- `heimdall-bootimg`, partitions `BOOT`/`SUPER` — kernel goes to the BOOT
  partition, the rootfs image is flashed **directly onto SUPER** (Android's
  ~9 GB dynamic-partition container). This is the simple flash path; the
  price is the 9 GB rootfs limit, cured in Chapter 8 by mounting `userdata`
  as `/home`.
- The `flash_offset_*` values and pagesize 4096 are the A72's mkbootimg
  parameters — wrong values = bootloader silently refuses the image.
- `rootfs_image_sector_size=4096` — the A72's UFS uses 4K sectors; without
  this the generated filesystem cannot be mounted by the initramfs.

**File 2 — `modules-initfs`:** an empty file (the display stack is built-in
with our config; nothing extra is needed in the initramfs):

```bash
touch ~/pmaports-610/device/testing/device-samsung-a72q/modules-initfs
```

**File 3 — `APKBUILD`:**

```
# Reference: <https://postmarketos.org/devicepkg>
# Maintainer: Your Name <your.real@email.example>
pkgname=device-samsung-a72q
pkgdesc="Samsung Galaxy A72"
pkgver=1
pkgrel=5
url="https://postmarketos.org"
license="MIT"
arch="aarch64"
options="!check !archcheck"
depends="
	linux-postmarketos-qcom-sm7125
	mkbootimg
	postmarketos-base
	swclock-offset
	soc-qcom-sm7125
	soc-qcom-sm7125-ucm
	losetup
"
makedepends="devicepkg-dev"
source="
	deviceinfo
	modules-initfs
"

subpackages="$pkgname-nonfree-firmware:nonfree_firmware"

build() {
	devicepkg_build $startdir $pkgname
}

package() {
	devicepkg_package $startdir $pkgname

	# compat: mkinitfs expects usr-merged paths, this rootfs is pre-usr-merge
	mkdir -p "$pkgdir"/usr/sbin
	printf '#!/bin/sh\nexec /sbin/losetup "$@"\n' > "$pkgdir"/usr/sbin/losetup
	chmod +x "$pkgdir"/usr/sbin/losetup
}

nonfree_firmware() {
	pkgdesc="GPU, venus, modem and WiFi/BT firmware"
	depends="
		firmware-samsung-a72q
		firmware-samsung-a72q-adreno
		firmware-samsung-a72q-adsp
		firmware-samsung-a72q-bluetooth
		firmware-samsung-a72q-cdsp
		firmware-samsung-a72q-ipa
		firmware-samsung-a72q-modem
		firmware-samsung-a72q-venus
		firmware-samsung-a72q-wlan
		soc-qcom-sm7125-nonfree-firmware
	"
	mkdir "$subpkgdir"
}

sha512sums=""
```

**The three non-obvious parts, each learned the hard way:**

1. **`losetup` in depends + the `/usr/sbin/losetup` wrapper script.** Current
   `postmarketos-mkinitfs` (a binary from official repos) demands
   `/usr/sbin/losetup`; the fork-era Alpine snapshot installs it at
   `/sbin/losetup` (pre-usr-merge). Without both fixes, `pmbootstrap install`
   dies in mkinitfs with `unable to add "/usr/sbin/losetup"`. A wrapper
   *script* is used instead of a symlink because a symlink to a target outside
   `$pkgdir` gets stripped from the package at build time.
2. **`Maintainer:` must be a syntactically valid RFC822 address** — current
   abuild validates it; `<rustam@localhost>`-style placeholders fail the build.
3. **The firmware subpackages are all listed explicitly.** With only the
   metapackage listed, apk's solver (mixing fork index and official index) can
   drop the subpackages, and you boot with no firmware at all.

**File 4 — the firmware package.** Copy it from the historical pmaports tree
(tag `v23.12` has it; the package is `firmware-samsung-a72q`, version
20220820):

```bash
git clone --depth 1 --branch v23.12 \
    https://gitlab.postmarketos.org/postmarketOS/pmaports.git /tmp/pmaports-v2312
cp -r /tmp/pmaports-v2312/device/testing/firmware-samsung-a72q ~/pmaports-610/device/testing/
```

> These 2022 blobs will be **partially rejected by your phone's TrustZone**
> (device-locked signatures). They still matter: the package creates the
> directory layout and provides the files that *are* accepted. Chapter 5
> overwrites the rejected ones with your phone's own copies. Do not skip the
> package.

### 3.2 One UI-package repair

The fork's Plasma Mobile metapackage references a package that no longer
exists (`index`, a retired app). Remove that one line or `pmbootstrap install`
fails dependency resolution:

```bash
grep -n "	index" ~/pmaports-610/main/postmarketos-ui-plasma-mobile/APKBUILD
# delete that line (it was line 19 at time of writing), e.g.:
sed -i '/^\tindex$/d' ~/pmaports-610/main/postmarketos-ui-plasma-mobile/APKBUILD
```

### 3.3 Checksums and init

```bash
pmbootstrap checksum device-samsung-a72q
pmbootstrap checksum firmware-samsung-a72q
pmbootstrap init      # now select samsung / a72q, plasma-mobile, openrc
```

`pmbootstrap checksum` regenerates the `sha512sums=` block from the actual
files — required after every edit to `deviceinfo`/`modules-initfs` (but not
for APKBUILD-only edits, where bumping `pkgrel` is what triggers rebuilds).

---

## Chapter 4 — Install and flash

### 4.1 The zap discipline

```bash
pmbootstrap zap
pmbootstrap install
```

**Why zap first, always after package changes:** this pmbootstrap/fork
combination does **not** reliably refresh an existing rootfs chroot when a
device package changed — the install step "completes" in seconds by reusing
stale state, and your fix never lands. `zap` deletes the chroots (built
packages are kept; only the ~7-minute rootfs assembly repeats). The
verification habit that saves rebuild cycles: before zapping, confirm your
change is really in the built apk:

```bash
tar tzf ~/a72-610/packages/edge/aarch64/device-samsung-a72q-1-r5.apk 2>/dev/null | grep losetup
# expected: usr/sbin/losetup
```

`pmbootstrap install` walks: package installation into the rootfs chroot →
mkinitfs → partition/image assembly → `DONE!`. Set a user password when
prompted. Every failure lands in `~/a72-610/log.txt`.

### 4.2 Flashing

Put the phone in **Download Mode**: power off → hold **Vol Up + Vol Down**
and plug the USB cable into the powered-off phone → at the warning screen
press Vol Up to continue.

```bash
pmbootstrap flasher flash_rootfs     # writes the rootfs image to SUPER
pmbootstrap flasher flash_kernel     # writes boot.img to BOOT
```

Both are heimdall under the hood. The phone reboots when heimdall finishes
each operation (re-enter Download Mode between the two if it boots away).
First boot ends at the Plasma Mobile greeter — with degraded graphics and no
Wi-Fi. That is expected; Chapter 5 fixes it.

### 4.3 The kernel-update loop you will repeat

Every later kernel change (Chapters 2 patches were done up front, but you
will iterate) is:

```bash
pmbootstrap build linux-postmarketos-qcom-sm7125 --src ~/sm7125-kernel --force --lax
pmbootstrap flasher flash_kernel                          # Download Mode
scp ~/a72-610/packages/edge/aarch64/linux-postmarketos-qcom-sm7125-*.apk rushtfy@<phone-ip>:/tmp/
# on the phone:
sudo apk add --allow-untrusted /tmp/linux-postmarketos-qcom-sm7125-*.apk
```

The scp/apk step syncs `/lib/modules` on the phone with the flashed kernel —
skip it and modules fail to load with version-magic mismatches. The apk
trigger will print `findfs: unable to resolve 'PARTLABEL=BOOT'` and exit 1 —
**this is harmless** (the on-device auto-reflash can't resolve Samsung's
partition label; the kernel you flashed via heimdall is the one that boots).

---

## Chapter 5 — First boot: networking, firmware, Wi-Fi

On first boot Plasma Mobile runs in software rendering (laggy), Wi-Fi does
not exist, and the modem crash-loops. All of this is the firmware situation
from Chapter 0 fact #1, plus three service/permission gaps. Work over USB.

### 5.1 USB networking (phone ↔ laptop)

The phone's gadget network is up by default: the phone is `172.16.42.1`, and
expects the laptop at `172.16.42.2`. Give the laptop a permanent profile that
survives the interface's name changing every boot (`enx…` names derive from a
randomized MAC):

```bash
# laptop
nmcli con add type ethernet con-name a72-usb ifname "*" \
    connection.autoconnect yes ipv4.method manual ipv4.addresses 172.16.42.2/24
nmcli con mod a72-usb match.driver "rndis_host,cdc_ether,cdc_ncm"
ssh rushtfy@172.16.42.1
```

Matching on the *driver* instead of the interface name is what makes the
profile stick across replugs and reboots.

**Give the phone internet through the laptop** (needed to install packages
before Wi-Fi works):

```bash
# laptop — NOTE: -o must be your real uplink interface (check `ip route | head -1`)
sudo sysctl net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -o wlo1 -j MASQUERADE
```

```bash
# phone
sudo ip route add default via 172.16.42.2
echo "nameserver 9.9.9.9" | sudo tee /etc/resolv.conf
ping -c 2 postmarketos.org
```

Two recurring traps: (a) the MASQUERADE rule does not survive laptop reboots
— re-add it; (b) NetworkManager on the phone periodically rewrites
`/etc/resolv.conf` — if `apk` suddenly reports `DNS: transient error`,
re-check resolv.conf and the default route first (Appendix A.5).

### 5.2 Firmware from the phone's own partitions

Diagnose first — this teaches you the failure signature:

```bash
dmesg | grep -i -E "remoteproc|zap|adreno" | head -n 15
```

Expect lines ending in `error -22` (TrustZone rejecting the packaged 2022
blobs) and/or `Direct firmware load … failed with error -2` (file missing).
The GPU zap rejection is why the UI is laggy: no zap shader → Adreno cannot
leave secure mode → software rendering.

**Mount the vendor firmware partitions** (read-only — these are the phone's
own, always-accepted copies):

```bash
sudo mkdir -p /mnt/apnhlos /mnt/modemfw
sudo mount -o ro /dev/disk/by-partlabel/apnhlos /mnt/apnhlos
sudo mount -o ro /dev/disk/by-partlabel/modem   /mnt/modemfw
ls /mnt/apnhlos/image/ | head; ls /mnt/modemfw/image/ | head
```

**Copy what the kernel needs** into the per-device firmware directory
(`/lib/firmware/qcom/sm7125/a72q/` — the path the DT's `firmware-name`
properties point at):

```bash
cd /lib/firmware/qcom/sm7125/a72q/
# modem: everything (split set + modem.mbn + the PD .jsn descriptors)
sudo cp /mnt/modemfw/image/modem.* .
# DSPs, video, IPA, wlan PD image, and the *.jsn PD descriptors:
sudo cp /mnt/apnhlos/image/adsp.*   /mnt/apnhlos/image/cdsp.*  .
sudo cp /mnt/apnhlos/image/venus.*  /mnt/apnhlos/image/ipa_fws.* .
sudo cp /mnt/apnhlos/image/wlanmdsp.* /mnt/apnhlos/image/*.jsn .
sudo cp /mnt/apnhlos/image/a615_zap.* .
```

The `.jsn` files matter: they are the protection-domain descriptors
`pd-mapper` reads to announce services (like the WLAN PD) to drivers.

### 5.3 pil-squasher: split → monolithic .mbn

The 6.10 drivers request **monolithic** files (`adsp.mbn`, `cdsp.mbn`,
`a615_zap.mbn`). Samsung's partitions carry mostly the **split** format
(`.mdt` + `.b00…bNN`), and a symlink `.mbn → .mdt` does **not** work (the
loader checks content, fails with `-22`). Convert with pil-squasher — build it
on the phone (it is tiny):

```bash
sudo apk add git build-essential
git clone https://github.com/linux-msm/pil-squasher.git
cd pil-squasher && make
cd /lib/firmware/qcom/sm7125/a72q/
for f in adsp cdsp a615_zap; do
    [ -f $f.mbn ] || sudo ~/pil-squasher/pil-squasher $f.mbn $f.mdt
done
ls -la a615_zap.mbn adsp.mbn cdsp.mbn modem.mbn
sudo reboot
```

`pil-squasher <out.mbn> <in.mdt>` reassembles the ELF from the split
segments — the output carries the same device-accepted signatures. After
reboot, the smoothness of the UI is your GPU verdict, and:

```bash
dmesg | grep -i -E "zap|adreno" | head -n 6   # rejections gone
```

(One boot-time zap error from the initramfs stage may remain — cosmetic; see
Appendix B.)

### 5.4 The modem and Wi-Fi chain

Wi-Fi on this platform is a dependency chain:
**rmtfs → modem remoteproc → pd-mapper announces the wlanmdsp PD →
tqftpserv serves it → ath10k_snoc binds → wlan0**. Every link must exist:

```bash
sudo apk add rmtfs pd-mapper tqftpserv msm-modem qrtr linux-firmware-ath10k
sudo rc-update add rmtfs default
sudo rc-update add pd-mapper default
sudo rc-update add tqftpserv default
sudo rc-update add msm-modem-uim-selection default
echo ath10k_snoc | sudo tee /etc/modules-load.d/ath10k.conf
```

**What each is for:**
- `rmtfs` — serves the `modemst1/modemst2/fsg` partitions to the modem
  (its NV storage). **Without it the modem watchdog-crashes in a loop**:
  `DOG detects stalled initialization` every ~60 s. This is the single most
  common "why does my modem crash" answer.
- `pd-mapper` / `tqftpserv` — userspace halves of the protection-domain
  mechanism; they publish and serve `wlanmdsp.mbn` to the modem DSP.
- `msm-modem` — udev machinery that auto-starts the modem remoteproc at boot.
- `linux-firmware-ath10k` — the WCN3990 board file (`board-2.bin`); the
  Samsung firmware set does not include it.
- The modules-load entry — `ath10k_snoc` is `=m` and nothing else pulls it in.

Start the chain now without rebooting:

```bash
sudo rc-service rmtfs start
sudo rc-service pd-mapper start; sudo rc-service tqftpserv start
echo start | sudo tee /sys/class/remoteproc/remoteproc0/state
sleep 8
sudo modprobe ath10k_snoc
dmesg | tail -n 10
ip link | grep wlan
```

Success signature: `remote processor 4080000.remoteproc is now up` with **no**
subsequent DOG crash, ath10k chatter (the repeated
`chan info: invalid frequency 0` warnings are cosmetic), and `wlan0` in
`ip link`. `qrtr-lookup` should list services (IPA control, TFTP, service
registry…) — an empty list means the modem is not actually up.

### 5.5 Polkit: let your user control networking

Plasma's network settings (and non-root `nmcli`) will refuse with *"Not
authorized to control networking"*. The rootfs ships a rule for *modifying*
saved connections but none for *activating* them. Add it:

```bash
sudo tee /etc/polkit-1/rules.d/50-networkmanager.rules > /dev/null << 'EOF'
polkit.addRule(function(action, subject) {
    if (action.id.indexOf("org.freedesktop.NetworkManager.") === 0 &&
        subject.isInGroup("netdev")) {
        return polkit.Result.YES;
    }
});
EOF
sudo rc-service polkit restart
```

Your user is already in `netdev` (pmbootstrap does that). Now connect:

```bash
nmcli device wifi list
nmcli device wifi connect "<SSID>" password "<password>"
```

Finally, one clean-boot test: `sudo reboot`, then verify with no manual steps
that all remoteprocs are `running`, wlan0 exists, and Wi-Fi reconnects:

```bash
for f in /sys/class/remoteproc/remoteproc*/state; do echo "$f: $(cat $f)"; done
nmcli device status | head -n 5
dmesg | grep -i -E "DOG|crash" | tail -n 3
```

From here on, SSH over Wi-Fi (`ssh rushtfy@<phone-lan-ip>`) frees the USB
port — which matters for the OTG chapter.

---

## Chapter 6 — Bluetooth

Bluetooth on the A72 is the WCN3990's BT half, attached over UART (`hci_qca`).
Getting it working took four independent fixes; two are already in your kernel
from Chapter 2 (the valid `local-bd-address`, and the built-in crypto). The
remaining two are firmware files and a boot-ordering workaround.

### 6.1 Firmware

```bash
sudo apk add linux-firmware-qca zstd
```

The driver requests two files at boot:
1. `qca/apbtfw11.tlv` — the firmware patch. `linux-firmware-qca` ships it as
   `.zst`; with `CONFIG_FW_LOADER_COMPRESS_ZSTD=y` (Chapter 2) the kernel
   loads it directly. On a kernel without that option, decompress:
   `cd /lib/firmware/qca && sudo unzstd -k apbtfw11.tlv.zst apnv11.bin.zst`.
2. `qca/sm7125/a72q/apnv11.bin` — the NV (calibration) file, at a
   **device-specific path** derived from the DT. Provide it:

```bash
sudo mkdir -p /lib/firmware/qca/sm7125/a72q
sudo unzstd -c /lib/firmware/qca/apnv11.bin.zst | sudo tee /lib/firmware/qca/sm7125/a72q/apnv11.bin > /dev/null
```

The success signature in dmesg is the full ladder:

```
Bluetooth: hci0: QCA Downloading qca/apbtfw11.tlv
Bluetooth: hci0: QCA Downloading qca/sm7125/a72q/apnv11.bin
Bluetooth: hci0: QCA setup on UART is completed
```

### 6.2 The boot-ordering workaround

Even with everything correct, the controller registered at early boot (~t=5s)
never completes its management-layer setup on this kernel — `hciconfig` shows
it UP, but `bluetoothctl list` is empty and `btmgmt info` reports zero
controllers. Reloading the driver after boot completes registration reliably
(root cause — some resource not ready at t=5 — remains unidentified). Install
the deterministic workaround:

```bash
sudo tee /etc/local.d/45-bt-reload.start > /dev/null << 'EOF'
#!/bin/sh
# WCN3990 BT registration fails when hci_uart loads at early boot on this
# kernel; a reload after boot settles it. Remove once the root cause is fixed.
modprobe -r hci_uart btqca 2>/dev/null
sleep 1
modprobe hci_uart
sleep 5
rc-service bluetooth restart
EOF
sudo chmod +x /etc/local.d/45-bt-reload.start
```

Do **not** also create a `modules-load.d` entry for `hci_uart` — early loading
is the thing being avoided. Reboot, wait ~30 s, then:

```bash
bluetoothctl list
# expected: Controller 00:1A:7D:DA:71:13 Samsung Galaxy A72 [default]
```

Pair audio devices normally (UI, or `bluetoothctl` → `power on`, `scan on`,
`pair <MAC>`, `connect <MAC>`).

> **Known failure mode:** the BT chip can wedge into a UART-unresponsive
> state — dmesg shows `command 0xfc00 tx timeout` and
> `Reading QCA version information failed (-110)` in a retry loop. No software
> action recovers it. The fix is a **full power-off** (not a reboot), ~10
> seconds off, then boot. See Appendix B.

---

## Chapter 7 — USB OTG host mode

The centerpiece. Plugging a mouse/keyboard/hub into the phone requires three
independent layers, and the third is the one no kernel — mainline or
otherwise — handles for this hardware:

| Layer | What | Where |
|---|---|---|
| 1. Controller role | DWC3 must be in *host* mode | debugfs `mode` file (DT patch from §2.2 makes it switchable) |
| 2. VBUS power | The phone must output 5 V | the `otg_vbus` sysfs switch (charger patch from §2.4) |
| 3. Data-path routing | The SM5714 **MUIC** must connect D+/D− to the SoC | i2c register write, explained below |

**Why layer 3 exists:** the SM5714's MUIC (micro-USB interface controller, at
i2c bus 4 address `0x25`) sits physically between the USB connector and the
SoC, switching the data lines between USB / UART / JTAG paths. Register `0x06`
(`MANUAL_SW`) controls the switch: D− in bits [5:3], D+ in bits [2:0], value
`001` = USB path, plus bit 7 = manual-mode enable. Its power-on state is
`0x00` — **all switches open**. In device mode this doesn't matter: the MUIC's
autodetection recognizes a real USB host (your PC) and routes automatically.
A host-mode accessory (a mouse) presents nothing the autodetection
recognizes, the switches stay open, and the xHCI port reads
`Powered Not-connected` forever — with the peripheral's LED lit, powered but
unheard. The fix is one write: `0x89` = manual mode + USB path both lines
(derivation: Samsung's `sm5714-muic.h`, `MANUAL_SW_USB = (0x1<<3)|(0x1<<0) =
0x09`, `+0x80` manual bit; Samsung's own driver performs exactly this via
`com_to_usb()` when it detects OTG).

### 7.1 The usb-mode script

```bash
sudo apk add i2c-tools
sudo tee /usr/local/bin/usb-mode > /dev/null << 'EOF'
#!/bin/sh
# usb-mode host|device — full role switch for samsung-a72q (6.10)
# host:   dwc3 -> host, SM5714 boost on, MUIC D+/D- -> USB (manual)
# device: reverse order, MUIC back to automatic

MODE_FILE=/sys/kernel/debug/usb/a600000.usb/mode
BOOST=/sys/bus/i2c/devices/4-0049/otg_vbus
MUIC_BUS=4
MUIC_ADDR=0x25
MUIC_MANUAL_SW=0x06

mount -t debugfs none /sys/kernel/debug 2>/dev/null

case "$1" in
host)
	echo host > "$MODE_FILE"
	echo 1 > "$BOOST"
	i2cset -y $MUIC_BUS $MUIC_ADDR $MUIC_MANUAL_SW 0x89
	;;
device)
	i2cset -y $MUIC_BUS $MUIC_ADDR $MUIC_MANUAL_SW 0x00
	echo 0 > "$BOOST"
	echo device > "$MODE_FILE"
	;;
status)
	echo "role:  $(cat "$MODE_FILE" 2>/dev/null)"
	echo "boost: $(cat "$BOOST" 2>/dev/null)"
	echo "muic:  $(i2cget -y $MUIC_BUS $MUIC_ADDR $MUIC_MANUAL_SW 2>/dev/null)"
	exit 0
	;;
*)
	echo "usage: usb-mode host|device|status"
	exit 1
	;;
esac
echo "usb-mode: $1 done"
EOF
sudo chmod +x /usr/local/bin/usb-mode
```

The ordering is deliberate: entering host mode is role → power → routing;
leaving is the exact reverse, ending with the MUIC back in automatic (`0x00`)
so device mode's autodetection — and therefore USB networking and charging —
works again.

### 7.2 Use and verify

```bash
sudo usb-mode host        # then plug OTG adapter + hub/mouse/keyboard
dmesg | tail -n 8
```

Success signature — the lines that never appear without layer 3:

```
usb 1-1: new full-speed USB device number 2 using xhci-hcd
hid-generic …: input,hidraw0: USB HID v1.11 Mouse [...]
```

Cursor appears on the Plasma screen; keyboards likewise. Deeper diagnostics
if not: `sudo cat /sys/kernel/debug/usb/xhci/xhci-hcd.1.auto/ports/port01/portsc`
— `Powered Not-connected` = data path (layer 3) not routed; peripheral LED
dark = power (layer 2) not on. Return to normal with `sudo usb-mode device`
and verify charging resumes (that is the boost-disable path proving itself).

Notes: host mode does not persist across reboots (deliberate — the default
state must be device mode so USB networking always works); the phone does not
charge while in host mode (it is *supplying* power); the 900 mA limit means a
bus-powered hub with several devices is fine, but spinning hard drives are
not. The upstreamable future form of all this is a small MUIC driver doing
the routing on role change — the register knowledge above is the hard part,
already done.

---

## Chapter 8 — Storage, desktop Java apps, quality of life

### 8.1 Reclaim the full internal storage

The rootfs lives on SUPER (~9 GB). Android's `userdata` partition — the
remaining ~100+ GB — sits untouched, holding old encrypted (unreadable)
Android data. Claim it as `/home`:

```bash
lsblk                                            # sanity: confirm userdata's size (~100+ GB)
sudo mkfs.ext4 -L userdata /dev/disk/by-partlabel/userdata

sudo mkdir -p /mnt/newhome
sudo mount /dev/disk/by-partlabel/userdata /mnt/newhome
sudo cp -a /home/. /mnt/newhome/                 # -a preserves ownership/permissions/symlinks
sudo umount /mnt/newhome

echo "PARTLABEL=userdata /home ext4 defaults,noatime 0 2" | sudo tee -a /etc/fstab
sudo reboot
```

**Line by line:** `mkfs.ext4` destroys the old Android data (already
unreadable — it was encrypted with keys that died with Android). The `cp -a`
migrates your existing home *before* the mount shadows it. The fstab entry
mounts by partition label (stable across boots), `noatime` avoids write
amplification on flash, `0 2` = no dump, fsck after root. After reboot,
`df -h /home` shows the full size. The old home contents remain on the root
partition underneath the mount — harmless; reclaimable later if the 9 GB root
gets tight.

### 8.2 Desktop Java applications (Minecraft as the case study)

Alpine's musl libc breaks LWJGL 3.3.x: the library statically bundles a
glibc-targeted libffi whose closure allocator SIGSEGVs on musl/aarch64
(`ffi_closure_alloc` in the crash log's `liblwjgl.so` frame). Consequence for
Minecraft: 1.8.9/1.16.5 (LWJGL 2/3.2) run natively; **1.21.x crashes at
startup, unfixably** — the fault is inside a statically linked component, so
neither `gcompat` nor library-path arguments can reach it.

The solution is a glibc userspace via Flatpak, installed **per-user** (system
Flatpak operations are polkit-denied):

```bash
flatpak --user remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak --user install -y flathub org.prismlauncher.PrismLauncher
```

(~1–2 GB of runtimes — this is why §8.1 comes first.) Existing instances copy
over instead of re-downloading:

```bash
mkdir -p ~/.var/app/org.prismlauncher.PrismLauncher/data/PrismLauncher
cp -r ~/.local/share/PrismLauncher/instances ~/.var/app/org.prismlauncher.PrismLauncher/data/PrismLauncher/ 2>/dev/null
```

Launch from the Plasma app grid, or from SSH with the session environment
injected (SSH sessions have no display variables — without these Qt dies
trying X11):

```bash
XDG_RUNTIME_DIR=/run/user/10000 WAYLAND_DISPLAY=wayland-0 QT_QPA_PLATFORM=wayland \
    flatpak run org.prismlauncher.PrismLauncher
```

The Flatpak brings its own glibc Java; remove any musl-era workaround JVM
arguments from instances. Results on this hardware: 1.21.5 at ~50 FPS on low
settings.

**Performance notes:**
- Options → Video Settings → **Menu Background Blur → OFF.** Since 1.21 the
  pause menu applies a Gaussian blur pass that is cheap on desktops and
  brutal on a mobile Adreno — this single setting fixes the "pause menu tanks
  the FPS" complaint.
- The F3 GPU indicator at 30–60% is **normal and not a problem**: vanilla
  Minecraft is single-core CPU-bound; the GPU having headroom means it is not
  the bottleneck. Fabric + Sodium is the established route to higher FPS.

---

## Appendix A — Failure modes and diagnostics encyclopedia

Everything here happened during the original port. Symptoms are given as
grep-able strings.

### A.1 Kernel build fails

- Always start with: `grep -B3 -A10 "error:" ~/a72-610/log.txt | tail -n 35`.
- **`invalid suffix … on integer constant`** naming a line that looks like a
  commit hash + message → a leftover fragment of a git **conflict marker**
  (the `>>>>>>>` was deleted but the rest of its line stayed). Delete that
  line. Lesson: after any hand-merge, verify with
  `grep -c "<<<<<<<\|>>>>>>>" <file>` *and* read the surrounding lines —
  a partial-line deletion defeats the marker grep.
- **DTC: `Label or path … not found` (pm6150l_gpio, dsi0, …)** → the `.dts`
  and `.dtsi` are from different eras (e.g. a 5.19-shaped `a72q.dts` in the
  6.10 tree after a bad cherry-pick resolution). Restore the file to the
  branch's own version: `git checkout origin/a72q-6.10 -- <path>`.
- Build dies in **seconds** → pre-compile failure (source prep, git state —
  e.g. an unfinished cherry-pick; `git status` in the kernel tree), not code.
- Cherry-picking the OTG/boost work between branches conflicts in exactly two
  files: take the *destination branch's* DTS wholesale (re-apply the 4-line
  usb node edit by hand), and hand-merge the charger keeping both sides.

### A.2 `pmbootstrap install` fails in mkinitfs

- **`unable to add "/usr/sbin/losetup"`** → the usr-merge path gap; §3.1's
  depends + wrapper script fix it. If the fix "doesn't take": (1) verify the
  edit actually saved (`sed -n '/^package/,/^}/p' APKBUILD`); (2) verify the
  built apk contains the file (`tar tzf <apk> | grep losetup`); (3) only then
  `pmbootstrap zap && pmbootstrap install`. This ordering exists because the
  #1 time sink is rebuilding a rootfs from a package that never contained the
  fix.
- **Stale chroot**: an install step that "finishes" suspiciously fast after a
  package change means the rootfs chroot was reused. `pmbootstrap zap` is the
  cure; make it a reflex after any device-package change.
- A dependency the solver can't find (e.g. `index`) → a fork-era package
  retired from official repos; delete the reference (§3.2 pattern).

### A.3 Firmware: the TrustZone / -22 / -2 taxonomy

- `Direct firmware load … failed with error -2` = **file not found** at the
  requested path. Read the path in the message literally — 6.10 uses
  per-device subdirectories (`qcom/sm7125/a72q/`, `qca/sm7125/a72q/`).
- `… error -22 initializing firmware` = file found, **content rejected**:
  either a foreign-device signature (use your phone's partition copies, §5.2)
  or a fake monolithic file (symlinked/renamed `.mdt` — must be a real
  pil-squasher product, §5.3).
- GPU symptoms of missing zap: laggy UI, `adreno` errors in dmesg, software
  rendering. One squashed 14 KB `a615_zap.mbn` fixes all of it.

### A.4 Modem and Wi-Fi chain triage

Work the chain in order; each link has a distinct signature:

| Symptom | Broken link | Fix |
|---|---|---|
| `DOG detects stalled initialization`, crash loop | rmtfs not running | §5.4: install + enable rmtfs, restart modem |
| modem `is available` but never `powering up` | nothing starts it | msm-modem package / manual `echo start` |
| ath10k silent after `Adding to iommu group` | modem down, or board file missing | start modem; install linux-firmware-ath10k |
| `qrtr-lookup` empty with modem "up" | QRTR link | check qrtr_smd module loaded |
| wlan0 exists, networks listed, connect denied | polkit | §5.5 rule |
| `chan info: invalid frequency 0` spam | nothing | cosmetic, ignore |

### A.5 Networking over USB stops working mid-session

`apk` saying `DNS: transient error` or downloads dying:
1. `cat /etc/resolv.conf` — NetworkManager rewrites it; re-echo the
   nameserver.
2. `ip route` — starting the modem brings up IPA/rmnet interfaces that can
   steal the default route; restore
   `default via 172.16.42.2 dev usb0`.
3. On the laptop: the MASQUERADE rule and `ip_forward` do not survive
   reboots; the `-o` interface must match the *current* uplink.

### A.6 SSH quirks

- `REMOTE HOST IDENTIFICATION HAS CHANGED` after any reinstall or when the
  phone's DHCP address is recycled: `ssh-keygen -R <ip>`, reconnect, verify
  the fingerprint stays consistent thereafter.
- `sudo` through an SSH pipe (`ssh phone "sudo …" < file`) fails (password
  prompt has no tty). Pattern that works: `scp` to `/tmp`, then run the sudo
  command in an interactive session.
- Shell portability: the phone's busybox ash rejects bashisms
  (`time ( … )` subshells); the laptop is bash. Know which side you're typing
  on — a `grep` that "isn't found" as `rep` is a clipped paste, not a missing
  tool.

### A.7 The pkgver race

If the phone ends up with the official binary kernel (no display, or
`uname -a` showing a version you didn't build): your local kernel package's
`pkgver` must exceed the official repo's (§2.5). The same applies to any
package that exists in both indexes.

### A.8 USB role-switch oddities

- `/sys/class/usb_role/...usb-role-switch/` exists but has **no `role`
  attribute** (`waiting_for_supplier` = 0): known half-probed state on this
  kernel. Use the debugfs file instead:
  `echo host > /sys/kernel/debug/usb/a600000.usb/mode`. Note debugfs listings
  appear *empty to non-root `ls`* — always `sudo` when checking.
- xHCI `portsc` reads `Powered Not-connected` with a powered, attached
  device → the MUIC data path is open; write `0x89` (Chapter 7). This
  signature on *any* kernel version is the MUIC, not the PHY.

### A.9 Bluetooth firmware ladder

Read the dmesg ladder top-down; it fails at exactly one rung:
1. `Failed to request file: qca/apbtfw11.tlv (-2)` → file absent or only
   `.zst` present on a kernel without zstd fw loading → install
   linux-firmware-qca; decompress or enable `CONFIG_FW_LOADER_COMPRESS_ZSTD`.
2. Same for `qca/sm7125/a72q/apnv11.bin` → the per-device NV path (§6.1).
3. `QCA setup on UART is completed` but `bluetoothctl list` empty → A.10.

### A.10 Controller exists but no mgmt index (the big BT one)

Signature: `hciconfig -a` shows hci0 UP RUNNING; `btmgmt info`,
interactive-btmgmt `extinfo`, and `bluetoothctl list` all show **zero**
controllers; no process holds an HCI socket (lsof clean); no blocked kernel
tasks (`echo w | sudo tee /proc/sysrq-trigger`).

Diagnosis path that worked: preload the BT crypto set
(`modprobe cmac ecdh_generic algif_hash algif_skcipher`), then
`modprobe -r hci_uart btqca && modprobe hci_uart` with `btmon` capturing —
if `Index Added` now fires, the boot-time registration lacked crypto (fix:
Chapter 2's `=y` set) and/or races something at t≈5 s (fix: the reload script,
§6.2). Also check the DT `local-bd-address` is not the `…:5A:AD` default
marker (§2.3) — that alone unlists the controller.

Two dead ends, documented so you skip them: `btmgmt public-addr` returns
`Invalid Index` in this state regardless of power state (the controller
isn't on *any* mgmt list to receive the command); and this bluez's btmgmt has
no non-interactive `unconf`/`extindex` — use interactive mode.

### A.11 Kernel/modules mismatch after flashing

`bluetoothctl` (or anything module-dependent) hanging or a subsystem silently
absent right after a kernel flash → `/lib/modules` is out of sync with the
flashed kernel. Verify `cat /proc/version` matches your build timestamp and
`zcat /proc/config.gz | grep <your option>` shows the new config; the fix is
the scp + `apk add --allow-untrusted` step of §4.3.

### A.12 GENI i2c / touchscreen DMA warning

A one-off `geni_i2c a84000.i2c: GPI transfer failed` + iommu warning in the
`irq/…-stmfts` context can appear under load. Touch usually survives. If
touch ever dies with this signature, the known workaround direction is
forcing the i2c controller from GPI DMA to FIFO mode. Watch-item, not a
current problem.

---

## Appendix B — Known issues and recovery

### Open issues (state at time of writing)

| Issue | Impact | Workaround / status |
|---|---|---|
| Shutdown/reboot sometimes hangs on a text screen | Annoyance | Three-button force-off (VolUp+VolDown+Power). Manual modem stop is clean (~3 s), so the modem is exonerated; culprit unidentified. Capture the last on-screen lines next time it happens. |
| BT chip wedges: `command 0xfc00 tx timeout`, version read `-110` | Bluetooth dead until power cycle | **Full poweroff** (not reboot), ~10 s off. Happened once after a heavy gaming session. |
| BT early-boot registration race | Would break BT at boot | Masked by `/etc/local.d/45-bt-reload.start`. Root cause open. |
| One boot-time `a615_zap` firmware error | None (GPU loads fine post-initramfs) | Cosmetic. Would be silenced by adding the zap to the initramfs. |
| `usb_role` class device half-probed (no `role` attr) | None | debugfs path used instead. |
| On-device kernel auto-reflash: `findfs: unable to resolve 'PARTLABEL=BOOT'` | apk trigger exits 1 | Harmless; heimdall is the flash path. |
| Host mode not persistent across reboot | By design | `sudo usb-mode host` after boot. |
| Audio | BT audio is the proven path | Speaker/wired output untested; the q6asm/APR stack assembles correctly in dmesg (unlike 5.19, where audio was unfixable). |

### Recovery / rollback

- **Phone won't boot after a kernel flash:** Download Mode always works
  (VolUp+VolDown+cable from power-off). Reflash the last-good `boot.img`
  (keep copies: `cp ~/a72-610/chroot_native/tmp/postmarketOS-export/boot.img
  ~/backups/boot-$(date +%F).img` after every good build), or rebuild and
  `pmbootstrap flasher flash_kernel`.
- **Rootfs damaged:** `pmbootstrap install` + `flash_rootfs` recreates it.
  Everything in this guide's Chapters 5–8 that lives on the rootfs
  (firmware copies, polkit rule, scripts, fstab) must be re-applied — which
  is precisely what this guide is for. `/home` on userdata survives a rootfs
  reflash untouched.
- **Back up the TrustZone-accepted firmware once it works:**
  `tar czf a72-firmware-$(date +%F).tar.gz -C / lib/firmware/qcom/sm7125/a72q lib/firmware/qca`
  and copy it to the laptop — it turns §5.2/§5.3 into a single untar on any
  future reinstall.

### The full end-state checklist

A healthy boot, hands-off, shows: all remoteprocs `running`; wlan0 up and
auto-connected; `bluetoothctl list` non-empty ~30 s after boot; UI smooth
(GPU active); charging works; `sudo usb-mode host` + hub → peripherals
enumerate and the cursor moves; `df -h /home` shows the full storage;
Prism Launcher (Flatpak) launches 1.21.x.

---

*End of guide. Every register value, path, and workaround above was verified
on hardware during July 2026 on kernel branch `a72q-6.10`
(6.10.0-sm7125 #2-postmarketos-qcom-sm7125).*
