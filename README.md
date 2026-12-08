# Fedora Kurulum Sonrası Ayarları

Hızlı açılış, Plymouth iptali (servis akışı) ve Fortnite (EAC Linux v2) için temel adımlar.

## 1. BIOS / UEFI ve Secure Boot
- BIOS: **Secure Boot = Enabled (Standard / Factory Keys)**, **TPM 2.0 = Enabled**, **IOMMU = Enabled**.
- Secure Boot sertifikalarını (`Microsoft UEFI CA 2023` ve `dbx`) güncelle:
  ```bash
  sudo fwupdmgr refresh --force && sudo fwupdmgr update
  ```
- MOK listesinde `fedoraca` dışında anahtar (`Ventoy` vb.) varsa sıfırla:
  ```bash
  mokutil --list-enrolled --short
  sudo mokutil --reset   # Gerekirse (mavi ekranda: Reset MOK → Yes → parola → Reboot)
  ```

## 2. Çekirdek Parametreleri ve GRUB
`rhgb quiet` kaldırılır, EAC v2 parametreleri eklenir ve GRUB bekleme süresi 3 saniye yapılır:
```bash
sudo grubby --update-kernel=ALL --remove-args="rhgb quiet" \
  --args="lockdown=integrity iommu.passthrough=0 intel_iommu=on amd_iommu=on sysctl.kernel.kexec_load_disabled=1"

sudo sed -i 's/^GRUB_TIMEOUT=.*/GRUB_TIMEOUT=3/' /etc/default/grub
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

## 3. Yalın `dracut` (`initramfs`)
> Şifresiz düz Btrfs kurulumu içindir (LUKS/LVM varsa `dm` ve `lvm` modüllerini çıkar).

```bash
sudo tee /etc/dracut.conf.d/99-fastboot.conf << 'EOF'
hostonly="yes"
hostonly_mode="strict"
i18n_install_all="no"
dracut_rescue_image="no"
omit_dracutmodules+=" plymouth stratis nfs iscsi lvm mdraid dm multipath cifs fcoe "
EOF

sudo dracut --regenerate-all --force
```

## 4. Gereksiz Servisleri Kapatma
```bash
sudo systemctl disable NetworkManager-wait-online.service
sudo systemctl disable --now stratisd.service lvm2-monitor.service ModemManager.service nfs-client.target rsyslog.service
```

## 5. `amdgpu` Erken Yükleme
```bash
sudo tee /etc/systemd/system/early-amdgpu.service << 'EOF'
[Unit]
Description=Load amdgpu early
DefaultDependencies=no
Before=systemd-udevd.service

[Service]
Type=simple
ExecStart=/usr/bin/modprobe amdgpu

[Install]
WantedBy=sysinit.target
EOF

sudo systemctl enable early-amdgpu.service
```

## 6. Doğrulama (`sudo reboot` sonrası)
```bash
systemd-analyze
mokutil --sb-state && mokutil --list-enrolled --short
cat /proc/cmdline
```

## Geri Alma
```bash
sudo rm -f /etc/dracut.conf.d/99-fastboot.conf /etc/systemd/system/early-amdgpu.service
sudo systemctl daemon-reload
sudo grubby --update-kernel=ALL --args="rhgb quiet"
sudo dracut --regenerate-all --force
```
