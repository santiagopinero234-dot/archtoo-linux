# Guia de Instalacion Manual de Archtoo Linux (Sin Script)

1. PARTICIONAR Y FORMATEAR EL DISCO (lsblk / cfdisk /dev/sda)
- UEFI:
  Particion 1: 512M (EFI System) -> mkfs.fat -F32 /dev/sda1
  Particion 2: Resto (Linux filesystem) -> mkfs.ext4 /dev/sda2
- BIOS (GPT):
  Particion 1: 2M (BIOS boot, sin formatear)
  Particion 2: Resto (Linux filesystem) -> mkfs.ext4 /dev/sda2

2. MONTAR PARTICIONES
mount /dev/sda2 /mnt
# Solo si es UEFI:
mkdir -p /mnt/boot/efi && mount /dev/sda1 /mnt/boot/efi

3. INSTALAR SISTEMA EN /mnt
- Opcion A (Clonar sistema de la ISO - Offline):
  rsync -aAX --info=progress2 --exclude={"/dev/*","/proc/*","/sys/*","/tmp/*","/run/*","/mnt/*","/media/*","/lost+found","/run/archiso/*","/boot/*","/etc/fstab"} / /mnt/
  mkdir -p /mnt/boot/grub
  cp "/usr/lib/modules/$(uname -r)/vmlinuz" /mnt/boot/vmlinuz-linux

- Opcion B (Instalacion pelada por red con pacstrap):
  pacstrap -K /mnt base base-devel linux linux-firmware networkmanager grub efibootmgr sudo nano git zsh distrobox podman

4. GENERAR FSTAB Y LIMPIAR RESIDUOS LIVE (Imprescindible en Opcion A)
genfstab -U /mnt > /mnt/etc/fstab
rm -f /mnt/etc/mkinitcpio.conf.d/archiso.conf

cat << 'MKCONF' > /mnt/etc/mkinitcpio.conf
MODULES=(ahci nvme sd_mod virtio_blk virtio_pci virtio_scsi)
BINARIES=()
FILES=()
HOOKS=(base udev autodetect microcode modconf kms keyboard keymap consolefont block filesystems fsck)
MKCONF

cat << 'PRESET' > /mnt/etc/mkinitcpio.d/linux.preset
ALL_config="/etc/mkinitcpio.conf"
ALL_kver="/boot/vmlinuz-linux"
PRESETS=('default' 'fallback')
default_image="/boot/initramfs-linux.img"
fallback_image="/boot/initramfs-linux-fallback.img"
fallback_options="-S autodetect"
PRESET

find /mnt/etc/lightdm -type f -name "*.conf" -exec sed -i -E "s/^autologin-user=/#autologin-user=/g" {} + 2>/dev/null || true

5. ENTRAR AL CHROOT Y CONFIGURAR
arch-chroot /mnt

ln -sf /usr/share/zoneinfo/America/Caracas /etc/localtime
hwclock --systohc
echo "archtoo" > /etc/hostname
echo "KEYMAP=us" > /etc/vconsole.conf

passwd
useradd -m -G wheel,audio,video,storage -s /bin/bash tu_usuario
passwd tu_usuario
echo "%wheel ALL=(ALL:ALL) ALL" > /etc/sudoers.d/wheel
chmod 440 /etc/sudoers.d/wheel

mkinitcpio -P

# Instalar GRUB (UEFI):
grub-install --target=x86_64-efi --efi-directory=/boot/efi --removable --recheck
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=Archtoo --recheck

# Instalar GRUB (BIOS):
# grub-install --target=i386-pc --recheck /dev/sda

grub-mkconfig -o /boot/grub/grub.cfg
systemctl enable NetworkManager

# Si quieres escritorio XFCE:
systemctl enable lightdm

# Si quieres dejarlo pelado (Solo TTY):
# systemctl disable lightdm 2>/dev/null || true
# systemctl set-default multi-user.target
# pacman -Rns --noconfirm xfce4 xfce4-goodies lightdm lightdm-gtk-greeter

6. SALIR Y REINICIAR
exit
umount -R /mnt
reboot
