# MSI Claw A1M (Ultra 5) + Bazzite Optimization Guide

> สรุปสิ่งที่ต้องแก้เพื่อให้ Bazzite ทำงานบน MSI Claw A1M (Intel Core Ultra 5 125H/135H + Intel Arc Graphics) ได้สมบูรณ์

---

## สารบัญ

1. [ภาพรวมปัญหา](#1-ภาพรวมปัญหา)
2. [Layer 1: Power Management / TDP](#2-layer-1-power-management--tdp)
3. [Layer 2: GPU / Display](#3-layer-2-gpu--display)
4. [Layer 3: Gamescope / Steam Gaming Mode](#4-layer-3-gamescope--steam-gaming-mode)
5. [Layer 4: WiFi / Bluetooth](#5-layer-4-wifi--bluetooth)
6. [Layer 5: Input / Controller / HHD](#6-layer-5-input--controller--hhd)
7. [Layer 6: Suspend / Resume](#7-layer-6-suspend--resume)
8. [Layer 7: Mesa / Vulkan / DX12](#8-layer-7-mesa--vulkan--dx12)
9. [ลำดับการทำ](#9-ลำดับการทำ)
10. [อ้างอิง](#10-อ้างอิง)

---

## 1. ภาพรวมปัญหา

| # | Component | สถานะปัจจุบัน | ปัญหา |
|---|-----------|--------------|-------|
| 1 | TDP Control | AMD `amdgpu` + `power_dpm` เท่านั้น | Intel ใช้ `intel_rapl` ต่างกัน |
| 2 | Backlight | `amdgpu_bl0` | Intel ใช้ `intel_backlight` |
| 3 | GPU Freq | `power_dpm_force_performance_level` | Intel Arc ใช้ GT freq sysfs |
| 4 | Gamescope | Intel Arc segfault (#3503) | ต้อง pin version หรือ patch |
| 5 | DX12 Games | ไม่เปิด (#3579) | Mesa ANV + Gamescope issue |
| 6 | Color Banding | ต้อง force composite (#4205) | ต้องตั้ง default |
| 7 | Unity Games | microfreeze (#4245) | Mesa/Gamescope |
| 8 | WiFi | MT7925 firmware | ต้องเช็คว่ารวมหรือยัง |
| 9 | Bluetooth | พังหลัง V43 (#4024) | kernel module issue |
| 10 | Suspend | หน้าจอดับ (#3985) | Intel S0ix quirk |
| 11 | HHD TDP | ไม่มี backend สำหรับ Intel (#3815) | ต้องเพิ่ม Intel RAPL backend |

---

## 2. Layer 1: Power Management / TDP

### 2.1 ปัญหา

ขณะนี้ Bazzite ใช้ `bazzite-tdpfix.service` และ udev rules ที่ออกแบบมาเฉพาะ AMD:
- `bazzite-tdpfix.service` → `Wants=modprobe@amdgpu.service` (ใช้เฉพาะ AMD)
- `30-steamdeck.rules` → เขียน `hwmon0/power1_cap` (AMD PPT path)

สำหรับ Intel Ultra 5 (Meteor Lake), power limit จะอยู่ที่:
```
/sys/devices/virtual/powercap/intel-rapl/intel-rapl:0/constraint_0_power_limit_uw
/sys/devices/virtual/powercap/intel-rapl/intel-rapl:0/constraint_1_power_limit_uw
/sys/devices/virtual/powercap/intel-rapl/intel-rapl:0/max_power_range_uw
```

### 2.2 สิ่งที่ต้องแก้

#### 2.2.1 udev rule — ทำให้ RAPL paths เขียนได้
```
ACTION=="add", SUBSYSTEM=="powercap", KERNEL=="intel-rapl", RUN+="/usr/bin/chmod a+w /sys/devices/virtual/powercap/intel-rapl/*/constraint_*"
```

#### 2.2.2 `bazzite-tdpfix` — ต้องทำให้ใช้ได้ทั้ง AMD และ Intel
- ถ้าตรวจเจอ Intel CPU → ใช้ RAPL แทน
- เปลี่ยน `Wants=modprobe@amdgpu.service` เป็น optional

#### 2.2.3 HHD TDP Backend
- ปัจจุบัน HHD ใช้ `ryzenadj` หรือ `/sys/class/hwmon/hwmon*/power1_cap`
- ต้องเพิ่ม Intel backend → `intel-rapl` powercap interface
- หรือใช้ `intel_rapl` sysfs โดยตรง

#### 2.2.4 Intel TDP Service
สร้าง `bazzite-intel-tdpfix.service` ใหม่ สำหรับ Intel โดยเฉพาะ:
- ตั้งค่า package power limits ที่ boot
- ทำงานร่วมกับ HHD power slider

### 2.3 ไฟล์ที่ต้องแก้

```
system_files/deck/shared/usr/lib/udev/rules.d/30-steamdeck.rules     → เพิ่ม Intel rule
system_files/deck/shared/usr/lib/systemd/system/bazzite-tdpfix.service → ทำให้ detect HW
system_files/deck/shared/usr/libexec/bazzite-tdpfix                   → Intel branch
```

---

## 3. Layer 2: GPU / Display

### 3.1 ปัญหา

ระบบ backlight และ GPU settings ทั้งหมด hardcode สำหรับ AMD:
- `/sys/class/backlight/amdgpu_bl0` → Intel ใช้ `intel_backlight`
- `/sys/class/drm/card0/device/power_dpm_force_performance_level` → path สำหรับ AMD เท่านั้น
- `/sys/class/drm/card0/device/pp_od_clk_voltage` → AMD path

### 3.2 Intel Arc GPU sysfs paths
```
/sys/class/backlight/intel_backlight/brightness
/sys/class/drm/card0/gt_cur_freq_mhz        → GPU frequency
/sys/class/drm/card0/gt_max_freq_mhz
/sys/class/drm/card0/gt_boost_freq_mhz
```

### 3.3 สิ่งที่ต้องแก้

1. **Backlight udev rule**: เพิ่ม rule สำหรับ `intel_backlight`
2. **GPU frequency rule**: เพิ่ม rule สำหรับ `gt_*_freq_mhz` paths
3. **Brightness slider in Steam**: ต้องรู้จัก `intel_backlight`

### 3.4 Color Banding Fix (Issue #4205)

ต้องตั้งค่า force composite เป็น default ใน Steam หรือผ่าน env:
```bash
export STEAM_GAMESCOPE_FORCE_COMPOSITE=1
```
หรือตั้งใน `gamescope-session` args

### 3.5 ไฟล์ที่ต้องแก้

```
system_files/deck/shared/usr/lib/udev/rules.d/30-steamdeck.rules
system_files/deck/shared/etc/environment                              → force composite
system_files/deck/shared/usr/lib/systemd/system/gamescope-session-plus → startup args
```

---

## 4. Layer 3: Gamescope / Steam Gaming Mode

### 4.1 ปัญหา

- Issue #3503: gamescope segfault บน Intel Arc หลังอัปเดต (Nov 2025)
- Issue #3579: DX12 games ไม่ทำงานใน Steam Gaming Mode
- Color banding (#4205)

### 4.2 สาเหตุ

Gamescope ใช้ Vulkan compositor ซึ่ง Intel Arc Mesa ANV driver อาจมี regression บางตัว

### 4.3 สิ่งที่ต้องแก้

1. **Pin gamescope version** ที่ทำงานกับ Intel Arc ได้
2. **เพิ่ม environment variables** สำหรับ Intel Arc workaround:
   - `ANV_QUEUE_THREAD_DISABLE=1`
   - `MESA_VK_WSI_DEBUG=sw`
   - `VK_ICD_FILENAMES` โยงไป Intel Vulkan ICD ที่ถูก
3. **Force composite** เป็น default บน Intel
4. **ทํา detection HW** ใน `gamescope-session-plus` start script

### 4.4 ไฟล์ที่ต้องแก้

```
system_files/deck/shared/usr/bin/startplasma-steamos-oneshot          → env vars
system_files/deck/shared/usr/lib/systemd/system/gamescope-session-plus/env → Intel overrides
installer/system_files/shared/usr/bin/on_gui_login.sh                 → HW detection
```

---

## 5. Layer 4: WiFi / Bluetooth

### 5.1 ปัญหา

- Issue #3965: Mediatek MT7925 WiFi พังหลังอัปเดต kernel
- Issue #4024: Bluetooth ไม่มี adapter หลัง V43

### 5.2 สิ่งที่ต้องตรวจสอบ

```bash
# เช็คว่าใช้ WiFi chip อะไร
lspci | grep Network
# MSI Claw A1M ใช้ Mediatek MT7925 หรือ Intel AX211
```

### 5.3 สิ่งที่ต้องแก้

1. ถ้าใช้ **MT7925** → ต้องใช้ kernel 6.17+ (มี fix สำหรับ MTK WiFi)
2. ถ้าใช้ **Intel AX211** → ต้องใช้ `iwlwifi` firmware ปัจจุบัน
3. เพิ่ม firmware files ใน `firmware/` directory ถ้าจำเป็น
4. ตรวจสอบว่า `linux-firmware` package version ครอบคลุม

---

## 6. Layer 5: Input / Controller / HHD

### 6.1 ปัญหา

- HHD (Handheld Daemon) ยังไม่มี Intel TDP backend (#3815)
- MSI Claw ใช้ controller แบบ Xbox/DualSense emulation ผ่าน HHD

### 6.2 สิ่งที่ต้องทำ

1. **ศึกษา HHD source** → ดูว่า TDP backend ทำงานยังไง
2. **เพิ่ม Intel RAPL driver** ใน HHD:
   - อ่านจาก `/sys/devices/virtual/powercap/intel-rapl/*/constraint_*_power_limit_uw`
   - เขียน power limit ผ่าน Inteli RAPL sysfs
3. **ตั้งค่า Claw controller quirks** ใน HHD config (ถ้าจำเป็น)

---

## 7. Layer 6: Suspend / Resume

### 7.1 ปัญหา

- Issue #3985: screen dark หลัง wake จาก suspend
- Intel Meteor Lake ใช้ S0ix (Modern Standby) ซึ่งอาจมีปัญหา

### 7.2 สิ่งที่ต้องลอง

1. **เปลี่ยน suspend mode** → `mem_sleep_default=deep` หรือ `s2idle`
2. **เพิ่ม udev rule** สำหรับ GPU reset หลัง wake
3. **ทดสอบ** ว่าปัญหาเกิดจาก BIOS หรือ kernel

### 7.3 ไฟล์

```
system_files/deck/shared/etc/default/grub                              → kernel params
 หรือ
installer/lorax_templates/                                            → kickstart kernel args
```

---

## 8. Layer 7: Mesa / Vulkan / DX12

### 8.1 ปัญหา

- Issue #3579: DX12 games (Ghost of Tsushima, Shadow of Tomb Raider) ใช้งานไม่ได้
- Issue #4245: Unity games microfreeze (Against the Storm, Tainted Grail)

### 8.2 สาเหตุที่เป็นไปได้

1. Mesa ANV Vulkan driver + Gamescope compositor เข้ากันไม่ได้
2. Intel Arc Vulkan driver ยังมี bugs สำหรับบาง game engine
3. DX12 → Vulkan translation (VKD3D-Proton) อาจมี Intel-specific bugs

### 8.3 สิ่งที่ต้องทดสอบ

1. **ทดสอบ Desktop Mode เทียบกับ Gaming Mode**
   - ถ้า Desktop Mode ใช้ได้ → ปัญหาอยู่ที่ Gamescope
   - ถ้า Desktop Mode ก็ไม่ได้ → ปัญหาอยู่ที่ Mesa/Vulkan driver
2. **ทดสอบ Proton version** ต่างๆ (Proton Experimental, GE-Proton)
3. **ทดสอบ env vars**:
   ```bash
   PROTON_ENABLE_NVAPI=1
   DXVK_HUD=1
   VKD3D_FEATURE_LEVEL=12_0
   RADV_PERFTEST=emulate_rt  # (AMD-specific แต่ดูว่าจะเทียบกับ Intel ยังไง)
   ```

### 8.4 ทางแก้ที่เป็นไปได้

1. **Upstream Mesa** → ติดตาม Mesa git patch สำหรับ Intel Arc
2. **Backport Vulkan fix** → cherry-pick patches ที่แก้ไข Intel ANV
3. **Gamescope workaround** → ถ้าปัญหาจาก Gamescope จริง:
   - ใช้ `--bypass-compositor` (ดีเลย์อาจเพิ่ม)
   - ใช้ `--force-composite`
   - หรือ downgrade gamescope version

---

## 9. ลำดับการทำ

### Phase 1: Foundation (เริ่มต้น)
- [ ] ตั้งค่า GitHub Actions build pipeline ให้ auto-build image
- [ ] ตรวจสอบว่า Mediatek MT7925 firmware ครบ
- [ ] สร้าง branch สำหรับเริ่มแก้

### Phase 2: Basic Compatibility
- [ ] แก้ udev rules → backlight, GPU freq สำหรับ Intel
- [ ] แก้ bazzite-tdpfix → ให้ทำงานบน Intel
- [ ] เพิ่ม force composite env เป็น default
- [ ] ทดสอบ build + boot

### Phase 3: Power Management
- [ ] เพิ่ม Intel RAPL udev rules
- [ ] สร้าง Intel TDP service
- [ ] ทดสอบ HHD power slider

### Phase 4: Gaming Stability
- [ ] ทดสอบ gamescope + DX12
- [ ] ถ้า gamescope ยังมี bug → pin version
- [ ] ทดสอบ Mesa ANV patches

### Phase 5: Refinement
- [ ] Suspend/resume fix
- [ ] HHD Intel backend
- [ ] Performance tuning

---

## 10. อ้างอิง

- Bazzite Issues ติดๆ:
  - [#3503](https://github.com/ublue-os/bazzite/issues/3503) — Gamescope segfault on Intel Arc
  - [#3579](https://github.com/ublue-os/bazzite/issues/3579) — DX12 not working on MSI Claw A1M
  - [#3815](https://github.com/ublue-os/bazzite/issues/3815) — TDP control not working on Intel
  - [#3965](https://github.com/ublue-os/bazzite/issues/3965) — WiFi broken after update
  - [#3985](https://github.com/ublue-os/bazzite/issues/3985) — Suspend screen dark
  - [#4024](https://github.com/ublue-os/bazzite/issues/4024) — Bluetooth not working V43
  - [#4205](https://github.com/ublue-os/bazzite/issues/4205) — Color banding
  - [#4245](https://github.com/ublue-os/bazzite/issues/4245) — Unity games microfreeze

- Intel Arc Linux Resources:
  - [Mesa Intel ANV](https://docs.mesa3d.org/drivers/anv.html)
  - [Intel GPU Tools](https://gitlab.freedesktop.org/drm/igt-gpu-tools)
  - [intel_rapl powercap](https://www.kernel.org/doc/html/latest/power/powercap/powercap.html)

---

> เอกสารนี้เป็นส่วนหนึ่งของ fork `A70III/bazzite` สำหรับ MSI Claw A1M optimization
> 
> สร้างเมื่อ: 2026-05-24
