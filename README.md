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

## 2. Çekirdek Parametreleri
`rhgb quiet` kaldırılır ve EAC v2 parametreleri eklenir:
```bash
sudo grubby --update-kernel=ALL --remove-args="rhgb quiet" \
  --args="lockdown=integrity iommu.passthrough=0 intel_iommu=on amd_iommu=on sysctl.kernel.kexec_load_disabled=1"
```

## 3. Fedora Kimliğini `basic` Yapma (KDE Etiketini Kaldırma)
`os-release` kimliğini `KDE Plasma Desktop Edition` yerine temel Fedora kimliğine çevirir, masaüstü `systemd` ön ayarlarını korur ve mevcut GRUB girdilerinden KDE etiketini temizler:
```bash
sudo dnf swap fedora-release-identity-kde fedora-release-identity-basic
sudo dnf install -y redhat-systemd-presets-desktop
sudo sed -i 's/ (KDE Plasma Desktop Edition)//g' /boot/loader/entries/*.conf
```

## 4. Minimalist GRUB Teması (`systemd-boot` Tarzı)
`JetBrains Mono NL` fontunu kurup saf siyah, çerçevesiz, ortalanmış tema ve 3 sn bekleme süresi ayarlar:
```bash
sudo dnf install -y jetbrains-mono-nl-fonts
sudo mkdir -p /boot/grub2/themes/sdboot
sudo grub2-mkfont -s 22 -o /boot/grub2/themes/sdboot/jetbrains-22.pf2 \
  "$(fc-match -f '%{file}' 'JetBrains Mono NL:style=Regular')"

sudo tee /boot/grub2/themes/sdboot/theme.txt << 'EOF'
title-text: ""
desktop-color: "#000000"
terminal-font: "JetBrains Mono NL Regular 22"

+ boot_menu {
    left = 50%-330
    top = 50%-120
    width = 820
    height = 300
    item_font = "JetBrains Mono NL Regular 22"
    item_color = "#777777"
    selected_item_color = "#ffffff"
    icon_width = 0
    icon_height = 0
    item_height = 36
    item_spacing = 8
    scrollbar = false
}

+ label {
    left = 0
    top = 88%
    width = 100%
    align = "center"
    id = "__timeout__"
    text = "%ds"
    font = "JetBrains Mono NL Regular 22"
    color = "#555555"
}
EOF

sudo sed -i 's/^GRUB_TIMEOUT=.*/GRUB_TIMEOUT=3/; s/^GRUB_TERMINAL_OUTPUT=.*/GRUB_TERMINAL_OUTPUT="gfxterm"/' /etc/default/grub
grep -q '^GRUB_GFXMODE=' /etc/default/grub || echo 'GRUB_GFXMODE=auto' | sudo tee -a /etc/default/grub
grep -q '^GRUB_THEME=' /etc/default/grub && \
  sudo sed -i 's|^GRUB_THEME=.*|GRUB_THEME="/boot/grub2/themes/sdboot/theme.txt"|' /etc/default/grub || \
  echo 'GRUB_THEME="/boot/grub2/themes/sdboot/theme.txt"' | sudo tee -a /etc/default/grub

sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

## 5. Yalın `dracut` (`initramfs`)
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

## 6. Gereksiz Servisleri Kapatma
```bash
sudo systemctl disable NetworkManager-wait-online.service
sudo systemctl disable --now stratisd.service lvm2-monitor.service ModemManager.service nfs-client.target rsyslog.service
```

## 7. `amdgpu` Erken Yükleme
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

## 8. Doğrulama (`sudo reboot` sonrası)
```bash
systemd-analyze
mokutil --sb-state && mokutil --list-enrolled --short
cat /proc/cmdline
```

## Geri Alma
```bash
sudo rm -rf /etc/dracut.conf.d/99-fastboot.conf /etc/systemd/system/early-amdgpu.service /boot/grub2/themes/sdboot
sudo sed -i 's/^GRUB_TERMINAL_OUTPUT=.*/GRUB_TERMINAL_OUTPUT="console"/; /^GRUB_THEME=/d; /^GRUB_GFXMODE=/d' /etc/default/grub
sudo systemctl daemon-reload
sudo grubby --update-kernel=ALL --args="rhgb quiet"
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
sudo dracut --regenerate-all --force
```
