# Моя VM для Linux-ДЗ


|Що|Значення|
|-|-|
|Ім'я VM (hostname)|devops|
|Мій комп'ютер (ОС і процесор)|Fedora Linux 45 (Workstation Edition) , Intel(R) Xeon(R) CPU E3-1505M v6 @ 3.00GHz|
|Гіпервізор і версія|Virt-manager 5.1.0|
|Драйвер / бекенд гіпервізора|kvm|
|Гостьова ОС|Ubuntu 26.04.1 LTS|
|Ядро (`uname -r`)|7.0.0-48-generic|
|Архітектура (`uname -m`)|x86_64|
|`systemd-detect-virt`|kvm|
|vCPU / RAM / диск|2 / 8 ГБ / 25 ГБ|
|Адреса VM|192.168.124.133|

## Як підключитися

```bash
ssh alex@192.168.124.133
```
## Чому цей гіпервізор

This hipervisor native for current OS and do not have sevurity issues.

## Що побачив зсередини VM

NAME  MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS

loop0   7:0    0  66.8M  1 loop /snap/core24/1643

loop1   7:1    0     4K  1 loop /snap/bare/5

loop2   7:2    0   616M  1 loop /snap/gnome-46-2404/184

loop3   7:3    0   1.5M  1 loop /snap/hwctl/123

loop4   7:4    0   402M  1 loop /snap/mesa-2404/1839

loop5   7:5    0   1.5M  1 loop /snap/hwctl/146

loop6   7:6    0  50.1M  1 loop /snap/snapd/27710

loop7   7:7    0 100.2M  1 loop /snap/multipass/20750

loop8   7:8    0  91.7M  1 loop /snap/gtk-common-themes/1535

sr0    11:0    1  1024M  1 rom  

vda   253:0    0    25G  0 disk 

alex@doofelshmits:~$ lspci | grep -i virtio 

00:01.0 VGA compatible controller: Red Hat, Inc. Virtio 1.0 GPU (rev 01)

01:00.0 Ethernet controller: Red Hat, Inc. Virtio 1.0 network device (rev 01)

03:00.0 Communication controller: Red Hat, Inc. Virtio 1.0 console (rev 01)

04:00.0 SCSI storage controller: Red Hat, Inc. Virtio 1.0 block device (rev 01)

05:00.0 Unclassified device \[00ff]: Red Hat, Inc. Virtio 1.0 balloon (rev 01)

06:00.0 Unclassified device \[00ff]: Red Hat, Inc. Virtio 1.0 RNG (rev 01)

