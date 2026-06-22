# U-Boot အခြေခံ Commands များ - လမ်းညွှန်ချက်

## မာတိကာ
1. [U-Boot နိဒါန်း](#u-boot-နိဒါန်း)
2. [အခြေခံ Commands များ](#အခြေခံ-commands-များ)
3. [Memory Commands များ](#memory-commands-များ)
4. [Boot Commands များ](#boot-commands-များ)
5. [Environment Variables](#environment-variables)
6. [Network Commands များ](#network-commands-များ)
7. [Storage Commands များ](#storage-commands-များ)
8. [အထူး Commands များ](#အထူး-commands-များ)

---

## U-Boot နိဒါန်း

**U-Boot** (Universal Boot Loader) သည် embedded systems များတွင် အသုံးပြုသော bootloader တစ်ခုဖြစ်ပါသည်။ Operating System (Linux, Android စသည်) များကို load လုပ်ပြီး boot ပြုလုပ်ရန်အတွက် အသုံးပြုပါသည်။

### U-Boot ဝင်ရောက်ခြင်း
- Device boot လုပ်နေစဉ် **Space** သို့မဟုတ် **Enter** key ကို နှိပ်ပါ
- `=>` prompt ပေါ်လာလျှင် U-Boot console ထဲ ဝင်ရောက်ပြီး ဖြစ်ပါသည်

---

## အခြေခံ Commands များ

### 1. help - အကူအညီ ရယူခြင်း

**ရည်ရွယ်ချက်:** U-Boot တွင် ရနိုင်သော commands များကို ကြည့်ရှုခြင်း

```bash
=> help
```

**အသုံးပြုပုံ (သီးသန့် command အတွက်):**
```bash
=> help <command_name>
```

**ဥပမာ:**
```bash
=> help md
md - memory display

Usage:
md [.b, .w, .l, .q] address [# of objects]
```

---

### 2. version - Version အချက်အလက်

**ရည်ရွယ်ချက်:** U-Boot version ကို စစ်ဆေးခြင်း

```bash
=> version
```

**ရလဒ် ဥပမာ:**
```
U-Boot 2023.04 (Apr 15 2023 - 10:30:00 +0000)
```

---

### 3. bdinfo - Board အချက်အလက်

**ရည်ရွယ်ချက်:** Board နှင့် hardware အချက်အလက်များကို ပြသခြင်း

```bash
=> bdinfo
```

**ပြသသော အချက်အလက်များ:**
- RAM size နှင့် address
- Flash memory အချက်အလက်
- Boot parameters
- MAC address
- IP configuration

---

### 4. reset - System ပြန်လည် စတင်ခြင်း

**ရည်ရွယ်ချက်:** System ကို restart လုပ်ခြင်း

```bash
=> reset
```

**သတိပြုရန်:** Save မလုပ်ထားသော environment variables များ ပျောက်သွားနိုင်ပါသည်။

---

## Memory Commands များ

### 1. md - Memory Display (ကြည့်ရှုခြင်း)

**ရည်ရွယ်ချက်:** Memory address မှ data များကို ဖတ်ပြီး ပြသခြင်း

**Syntax:**
```bash
=> md[.b|.w|.l|.q] <address> [length]
```

**Options:**
- `.b` - byte (8-bit)
- `.w` - word (16-bit)
- `.l` - long (32-bit) - default
- `.q` - quad (64-bit)

**ဥပမာများ:**
```bash
# 32-bit ဖြင့် address 0x80000000 မှ 16 values ဖတ်ခြင်း
=> md.l 0x80000000 16

# Byte ဖြင့် 256 bytes ဖတ်ခြင်း
=> md.b 0x82000000 256

# Word ဖြင့် ဖတ်ခြင်း
=> md.w 0x80000000 8
```

---

### 2. mm - Memory Modify (ပြင်ဆင်ခြင်း)

**ရည်ရွယ်ချက်:** Memory location များကို interactive ပြင်ဆင်ခြင်း

**Syntax:**
```bash
=> mm[.b|.w|.l|.q] <address>
```

**အသုံးပြုပုံ:**
```bash
=> mm.l 0x80000000
80000000: 00000000 ? 12345678    # 12345678 ဟု ထည့်သွင်းပါ
80000004: 00000000 ? .           # . နှိပ်ပြီး ထွက်ပါ
```

---

### 3. mw - Memory Write (ရေးသားခြင်း)

**ရည်ရွယ်ချက်:** Memory address တစ်ခုတွင် value တစ်ခုကို ရေးသားခြင်း

**Syntax:**
```bash
=> mw[.b|.w|.l|.q] <address> <value> [count]
```

**ဥပမာများ:**
```bash
# Address 0x80000000 တွင် 0xFF ရေးခြင်း
=> mw.l 0x80000000 0xFF

# 100 locations များကို 0x00 ဖြင့် ဖြည့်ခြင်း (memory clear)
=> mw.l 0x80000000 0x00 100
```

---

### 4. cp - Memory Copy (ကူးယူခြင်း)

**ရည်ရွယ်ချက်:** Memory တစ်ခုမှ အခြားတစ်ခုသို့ data ကူးယူခြင်း

**Syntax:**
```bash
=> cp[.b|.w|.l|.q] <source> <destination> <count>
```

**ဥပမာ:**
```bash
# 0x80000000 မှ 0x82000000 သို့ 1024 bytes ကူးယူခြင်း
=> cp.b 0x80000000 0x82000000 1024

# Long word format ဖြင့် 256 units ကူးယူခြင်း
=> cp.l 0x80000000 0x82000000 256
```

---

### 5. cmp - Memory Compare (နှိုင်းယှဉ်ခြင်း)

**ရည်ရွယ်ချက်:** Memory နှစ်ခု၏ contents များကို နှိုင်းယှဉ်ခြင်း

**Syntax:**
```bash
=> cmp[.b|.w|.l|.q] <addr1> <addr2> <count>
```

**ဥပမာ:**
```bash
=> cmp.b 0x80000000 0x82000000 1024
Total of 0 byte(s) were the same   # တူညီပါက
```

---

## Boot Commands များ

### 1. bootm - Boot from Memory

**ရည်ရွယ်ချက်:** Memory ထဲမှ kernel image ကို boot လုပ်ခြင်း

**Syntax:**
```bash
=> bootm [kernel_addr] [ramdisk_addr] [dtb_addr]
```

**ဥပမာများ:**
```bash
# Kernel image ကို 0x80000000 မှ boot လုပ်ခြင်း
=> bootm 0x80000000

# Kernel, ramdisk နှင့် device tree ပါဝင်သော boot
=> bootm 0x80000000 0x82000000 0x83000000

# Ramdisk မရှိဘဲ boot လုပ်ခြင်း
=> bootm 0x80000000 - 0x83000000
```

---

### 2. bootz - Boot zImage

**ရည်ရွယ်ချက်:** Linux zImage (compressed kernel) ကို boot လုပ်ခြင်း

**Syntax:**
```bash
=> bootz [kernel_addr] [ramdisk_addr] [dtb_addr]
```

**ဥပမာ:**
```bash
=> bootz 0x80000000 - 0x83000000
```

---

### 3. booti - Boot Image (ARM64)

**ရည်ရွယ်ချက်:** ARM64 architecture အတွက် Image format boot လုပ်ခြင်း

**Syntax:**
```bash
=> booti [kernel_addr] [ramdisk_addr] [dtb_addr]
```

**ဥပမာ:**
```bash
=> booti 0x80000000 0x82000000 0x83000000
```

---

### 4. boot - Boot Default

**ရည်ရွယ်ချက်:** Default boot command ကို run လုပ်ခြင်း

```bash
=> boot
```

**မှတ်ချက်:** `bootcmd` environment variable တွင် သတ်မှတ်ထားသော command ကို execute လုပ်ပါသည်။

---

### 5. run - Command Run လုပ်ခြင်း

**ရည်ရွယ်ချక်:** Environment variable တစ်ခုတွင် သိမ်းထားသော commands များကို run လုပ်ခြင်း

**Syntax:**
```bash
=> run <variable_name>
```

**ဥပမာ:**
```bash
=> run bootcmd
=> run netboot
```

---

## Environment Variables

### 1. printenv - Variables ကြည့်ရှုခြင်း

**ရည်ရွယ်ချက်:** Environment variables များကို ပြသခြင်း

```bash
# အားလုံး ပြသခြင်း
=> printenv

# တစ်ခုတည်း ပြသခြင်း
=> printenv bootcmd
```

**အရေးကြီးသော Variables:**
- `bootcmd` - Default boot command
- `bootargs` - Kernel boot arguments
- `ipaddr` - IP address
- `serverip` - TFTP server IP
- `ethaddr` - MAC address
- `loadaddr` - Default load address

---

### 2. setenv - Variable သတ်မှတ်ခြင်း

**ရည်ရွယ်ချက်:** Environment variable တစ်ခုကို သတ်မှတ်ခြင်း သို့မဟုတ် ပြင်ဆင်ခြင်း

**Syntax:**
```bash
=> setenv <variable_name> <value>
```

**ဥပမာများ:**
```bash
# IP address သတ်မှတ်ခြင်း
=> setenv ipaddr 192.168.1.100

# Boot arguments သတ်မှတ်ခြင်း
=> setenv bootargs console=ttyS0,115200 root=/dev/mmcblk0p2 rw

# Multiple commands သတ်မှတ်ခြင်း
=> setenv bootcmd 'mmc dev 0; mmc read 0x80000000 0x800 0x4000; bootm 0x80000000'

# Variable ဖျက်ခြင်း
=> setenv bootcmd
```

---

### 3. saveenv - Variables သိမ်းဆည်းခြင်း

**ရည်ရွယ်ချက်:** Environment variables များကို persistent storage တွင် သိမ်းဆည်းခြင်း

```bash
=> saveenv
```

**အရေးကြီးသော မှတ်ချက်:**
- `saveenv` မလုပ်ပါက reset လုပ်သောအခါ ပြောင်းလဲမှုများ ပျောက်သွားပါမည်
- Flash သို့မဟုတ် EEPROM တွင် သိမ်းဆည်းပါသည်

---

### 4. env default - Default ပြန်သတ်မှတ်ခြင်း

**ရည်ရွယ်ချက်:** Environment variables များကို default values များသို့ ပြန်သတ်မှတ်ခြင်း

```bash
# အားလုံးကို default ပြန်သတ်မှတ်ခြင်း
=> env default -a

# သိမ်းဆည်းပြီး reset လုပ်ခြင်း
=> env default -a -f
=> saveenv
=> reset
```

---

## Network Commands များ

### 1. ping - Network စစ်ဆေးခြင်း

**ရည်ရွယ်ချက်:** Network connectivity စစ်ဆေးခြင်း

```bash
=> ping <ip_address>
```

**ဥပမာ:**
```bash
=> ping 192.168.1.1
```

**ရလဒ်:**
```
host 192.168.1.1 is alive
```

---

### 2. dhcp - DHCP IP ရယူခြင်း

**ရည်ရွယ်ချက်:** DHCP server မှ IP address အလိုအလျောက် ရယူခြင်း

```bash
=> dhcp
```

**ရလဒ် ဥပမာ:**
```
DHCP client bound to address 192.168.1.100
```

---

### 3. tftp - TFTP Download

**ရည်ရွယ်ချက်:** TFTP server မှ file download လုပ်ခြင်း

**Syntax:**
```bash
=> tftp [load_address] <filename>
```

**အသုံးပြုပုံ:**

**အဆင့် 1: Network configuration:**
```bash
=> setenv ipaddr 192.168.1.100
=> setenv serverip 192.168.1.50
=> setenv netmask 255.255.255.0
```

**အဆင့် 2: File download:**
```bash
=> tftp 0x80000000 uImage
```

**ဥပမာ (အပြည့်အစုံ):**
```bash
=> setenv ipaddr 192.168.1.100
=> setenv serverip 192.168.1.50
=> tftp 0x80000000 zImage
=> tftp 0x83000000 devicetree.dtb
=> bootz 0x80000000 - 0x83000000
```

---

### 4. nfs - NFS Boot

**ရည်ရွယ်ချက်:** Network File System မှ file များကို load လုပ်ခြင်း

**Syntax:**
```bash
=> nfs [load_address] <server_ip>:<file_path>
```

**ဥပမာ:**
```bash
=> nfs 0x80000000 192.168.1.50:/tftpboot/zImage
```

---

## Storage Commands များ

### 1. MMC/SD Card Commands

#### mmc list - Device များ ကြည့်ရှုခြင်း

```bash
=> mmc list
```

#### mmc dev - Device ရွေးချယ်ခြင်း

```bash
# Device 0 ရွေးချယ်ခြင်း
=> mmc dev 0

# Device 1, partition 2 ရွေးချယ်ခြင်း
=> mmc dev 1 2
```

#### mmc info - အချက်အလက် ကြည့်ရှုခြင်း

```bash
=> mmc info
```

#### mmc read - Memory သို့ ဖတ်ယူခြင်း

**Syntax:**
```bash
=> mmc read <memory_address> <block_number> <block_count>
```

**ဥပမာ:**
```bash
# Block 0x800 မှ 0x4000 blocks များကို memory 0x80000000 သို့ ဖတ်ယူခြင်း
=> mmc read 0x80000000 0x800 0x4000
```

**မှတ်ချက်:**
- 1 block = 512 bytes
- Block number သည် sector number ဖြစ်ပါသည်

#### mmc write - Memory မှ ရေးသားခြင်း

**Syntax:**
```bash
=> mmc write <memory_address> <block_number> <block_count>
```

**ဥပမာ:**
```bash
=> mmc write 0x80000000 0x800 0x4000
```

**သတိပြုရန်:** မှားယွင်းစွာ ရေးသားခြင်းက storage ကို ပျက်စီးစေနိုင်ပါသည်။

#### mmc erase - Blocks များ ဖျက်ခြင်း

**Syntax:**
```bash
=> mmc erase <block_number> <block_count>
```

---

### 2. Flash Commands

#### flinfo - Flash အချက်အလက်

```bash
=> flinfo
```

#### erase - Flash Sector ဖျက်ခြင်း

**Syntax:**
```bash
=> erase <start_address> <end_address>
```

**ဥပမာ:**
```bash
=> erase 0x40000000 0x4007FFFF
```

#### cp.b - Flash သို့ ကူးယူခြင်း

```bash
# Memory မှ Flash သို့ ကူးယူခြင်း
=> cp.b 0x80000000 0x40000000 0x100000
```

---

### 3. USB Commands

#### usb start - USB Initialize

```bash
=> usb start
```

#### usb storage - Storage Devices များ

```bash
=> usb storage
```

#### usb info - USB အချက်အလက်

```bash
=> usb info
```

#### usb read - USB မှ ဖတ်ယူခြင်း

```bash
=> usb read 0x80000000 0x0 0x1000
```

---

## အထူး Commands များ

### 1. iminfo - Image Information

**ရည်ရွယ်ချက်:** U-Boot image format ၏ အချက်အလက်များကို ကြည့်ရှုခြင်း

```bash
=> iminfo 0x80000000
```

**ပြသသော အချက်အလက်များ:**
- Image type
- Compression type
- Load address
- Entry point
- Image size
- Checksum

---

### 2. crc32 - Checksum တွက်ချက်ခြင်း

**ရည်ရွယ်ချက်:** Memory region တစ်ခု၏ CRC32 checksum ကို တွက်ချက်ခြင်း

**Syntax:**
```bash
=> crc32 <address> <length>
```

**ဥပမာ:**
```bash
=> crc32 0x80000000 0x100000
```

---

### 3. sleep - ခေတ္တရပ်နားခြင်း

**ရည်ရွယ်ချက်:** Command execution ကို ခေတ္တရပ်နားခြင်း

**Syntax:**
```bash
=> sleep <seconds>
```

**ဥပမာ:**
```bash
# 5 စက္ကန့် ခေတ္တရပ်နားခြင်း
=> sleep 5
```

---

### 4. echo - Text ပြသခြင်း

**ရည်ရွယ်ချက်:** Text ကို console တွင် ပြသခြင်း

```bash
=> echo "Booting from MMC..."
```

---

### 5. test - Conditional Testing

**ရည်ရွယ်ချက်:** Conditions များကို test လုပ်ခြင်း (scripting အတွက်)

**ဥပမာများ:**
```bash
# String နှိုင်းယှဉ်ခြင်း
=> if test "$bootmode" = "mmc"; then echo "MMC mode"; fi

# Numeric နှိုင်းယှဉ်ခြင်း
=> if test $bootcount -gt 3; then echo "Too many boots"; fi
```

---

## လက်တွေ့ အသုံးပြုမှု ဥပမာများ

### ဥပမာ 1: MMC မှ Linux Boot လုပ်ခြင်း

```bash
# MMC device ရွေးချယ်ခြင်း
=> mmc dev 0

# Kernel ကို memory သို့ ဖတ်ယူခြင်း (block 0x800, size 0x4000)
=> mmc read 0x80000000 0x800 0x4000

# Device tree ဖတ်ယူခြင်း (block 0x5000, size 0x100)
=> mmc read 0x83000000 0x5000 0x100

# Boot arguments သတ်မှတ်ခြင်း
=> setenv bootargs console=ttyS0,115200 root=/dev/mmcblk0p2 rw rootwait

# Kernel boot လုပ်ခြင်း
=> bootz 0x80000000 - 0x83000000
```

---

### ဥပမာ 2: TFTP Network Boot

```bash
# Network configuration
=> setenv ipaddr 192.168.1.100
=> setenv serverip 192.168.1.50
=> setenv netmask 255.255.255.0

# Files download လုပ်ခြင်း
=> tftp 0x80000000 zImage
=> tftp 0x83000000 am335x-boneblack.dtb

# Boot arguments
=> setenv bootargs console=ttyO0,115200n8 root=/dev/nfs nfsroot=192.168.1.50:/nfs/rootfs ip=dhcp

# Boot လုပ်ခြင်း
=> bootz 0x80000000 - 0x83000000
```

---

### ဥပမာ 3: Kernel Image ကို MMC သို့ ရေးသားခြင်း

```bash
# Network မှ kernel download လုပ်ခြင်း
=> tftp 0x80000000 zImage

# File size စစ်ဆေးခြင်း (bytes)
=> printenv filesize

# Bytes ကို blocks သို့ ပြောင်းလဲခြင်း (filesize / 512)
# ဥပမာ: filesize = 0x400000 (4MB) = 0x8000 blocks

# MMC device ရွေးချယ်ခြင်း
=> mmc dev 0

# Memory မှ MMC သို့ ရေးသားခြင်း
=> mmc write 0x80000000 0x800 0x8000

# Verify လုပ်ခြင်း
=> mmc read 0x82000000 0x800 0x8000
=> cmp.b 0x80000000 0x82000000 0x400000
```

---

### ဥပမာ 4: Auto Boot Script တည်ဆောက်ခြင်း

```bash
# Boot script တည်ဆောက်ခြင်း
=> setenv bootcmd 'echo Booting from MMC...; mmc dev 0; mmc read 0x80000000 0x800 0x4000; mmc read 0x83000000 0x5000 0x100; bootz 0x80000000 - 0x83000000'

# Boot delay သတ်မှတ်ခြင်း (စက္ကန့်)
=> setenv bootdelay 3

# Boot arguments
=> setenv bootargs console=ttyS0,115200 root=/dev/mmcblk0p2 rw rootwait

# သိမ်းဆည်းခြင်း
=> saveenv

# Reset လုပ်ပြီး test လုပ်ခြင်း
=> reset
```

---

### ဥပမာ 5: Memory Test လုပ်ခြင်း

```bash
# Pattern ရေးသားခြင်း
=> mw.l 0x80000000 0xAAAAAAAA 0x1000

# အတည်ပြုစစ်ဆေးခြင်း
=> md.l 0x80000000 16

# မတူညီသော pattern
=> mw.l 0x80000000 0x55555555 0x1000
=> md.l 0x80000000 16

# Memory copy test
=> mw.l 0x80000000 0x12345678 0x100
=> cp.l 0x80000000 0x81000000 0x100
=> cmp.l 0x80000000 0x81000000 0x100
```

---

## အသုံးဝင်သော Tips များ

### 1. Command History အသုံးပြုခြင်း
- **↑ (Up Arrow)**: Previous command
- **↓ (Down Arrow)**: Next command
- **Tab**: Command auto-completion

### 2. Command Chaining
Multiple commands များကို semicolon (`;`) ဖြင့် ချိတ်ဆက်နိုင်ပါသည်:
```bash
=> mmc dev 0; mmc read 0x80000000 0x800 0x4000; bootm 0x80000000
```

### 3. Environment Variables တွင် Commands သိမ်းဆည်းခြင်း
```bash
=> setenv myboot 'mmc dev 0; mmc read 0x80000000 0x800 0x4000; bootm'
=> run myboot
```

### 4. Boot ကို ရပ်တန့်ခြင်း
Boot လုပ်နေစဉ် **Ctrl+C** သို့မဟုတ် **Space** နှိပ်ပါ

### 5. Hexadecimal နှင့် Decimal
- Hexadecimal: `0x` prefix အသုံးပြုပါ (ဥပမာ: `0x80000000`)
- Decimal: prefix မလိုအပ်ပါ (ဥပမာ: `1024`)

---

## အမှားများနှင့် ဖြေရှင်းနည်းများ

### 1. "Unknown command" error
**အကြောင်းရင်း:** Command ကို support မလုပ်ခြင်း သို့မဟုတ် စာလုံးပေါင်း မှားခြင်း

**ဖြေရှင်းနည်း:**
```bash
=> help        # Available commands ကြည့်ပါ
```

### 2. "Bad Magic Number" error
**အကြောင်းရင်း:** Image format မှားယွင်းခြင်း သို့မဟုတ် corrupted image

**ဖြေရှင်းနည်း:**
```bash
=> iminfo 0x80000000    # Image information စစ်ဆေးပါ
```

### 3. Network timeout errors
**အကြောင်းရင်း:** Network configuration မှားယွင်းခြင်း

**ဖြေရှင်းနည်း:**
```bash
=> printenv ipaddr serverip netmask
=> ping $serverip    # Connection test
```

### 4. MMC read/write errors
**အကြောင်းရင်း:** Device မရွေးချယ်ခြင်း သို့မဟုတ် wrong block number

**ဖြေရှင်းနည်း:**
```bash
=> mmc list
=> mmc dev 0
=> mmc info
```

---

## လုံခြုံရေး သတိပြုချက်များ

### 1. Environment Variables သိမ်းဆည်းခြင်း
`saveenv` မလုပ်မီ changes များကို သေချာ စစ်ဆေးပါ။ မှားယွင်းသော bootcmd က system ကို boot မတက်အောင် ဖြစ်စေနိုင်ပါသည်။

### 2. Memory Addresses
System ၏ memory map ကို နားလည်ပြီး မှန်ကန်သော addresses များ အသုံးပြုပါ။

### 3. Flash/MMC Write Operations
Storage device များသို့ ရေးသားခြင်းက data loss ဖြစ်စေနိုင်သောကြောင့် သေချာစွာ backup ယူပြီးမှ ပြုလုပ်ပါ။

### 4. Network Security
Production environments များတွင် TFTP boot ကို disable လုပ်ထားသင့်ပါသည်။

---

## နိဂုံး

U-Boot သည် powerful bootloader တစ်ခုဖြစ်ပြီး embedded Linux development အတွက် မရှိမဖြစ် အရေးကြီးပါသည်။ ဤ manual တွင် ပါဝင်သော commands များကို လေ့လာအသုံးချခြင်းဖြင့် device boot process ကို ထိန်းချုပ်နိုင်မည် ဖြစ်ပါသည်။

### နောက်ထပ် သင်ယူရန်

1. **U-Boot Scripting**: Advanced automation
2. **Device Tree**: Hardware configuration
3. **Secure Boot**: Image verification
4. **Custom Commands**: U-Boot customization

### အကိုးအကား

- U-Boot Official Documentation: https://u-boot.readthedocs.io/
- U-Boot Source Code: https://source.denx.de/u-boot/u-boot

---

**မှတ်ချက်:** ဤ manual သည် U-Boot 2023.x version ကို အခြေခံပြီး ရေးသားထားခြင်း ဖြစ်ပါသည်။ Version အလိုက် commands များ အနည်းငယ် ကွဲပြားနိုင်ပါသည်။

---

**ရေးသားသူ:** GitHub Copilot  
**နောက်ဆုံး Update:** June 22, 2026
