## Build iPXE syntaxe

iPXE is built using a command-line something like this: `make bin/ipxe.pxe`
```
make [platform]/[driver].[extension]
```

### Platforms
Currently supported platforms are:
* bin (alias for bin-i386-pcbios)
* bin-i386-pcbios
* bin-i386-efi
* bin-i386-linux
* bin-x86_64-efi
* bin-x86_64-linux
* bin-x86_64-pcbios
* bin-arm32-efi
* bin-arm64-efi    
-efi platforms can also have an additional -sb at the end. Used when submitting binaries for Secure Boot signing.
* bin-i386-efi-sb
* bin-x86_64-efi-sb
* bin-arm32-efi-sb
* bin-arm64-efi-sb

### Driver
As the subtitle suggests this is the kind of driver to include in the build
* _ipxe_ builds one binary with (almost) all PCI based NIC drivers that iPXE has
* _intel_ or other driver file found in the sources builds for that driver
* _808610de_ binary with driver for specific PCI device with given pci-id. See [list of hardware](https://ipxe.org/appnote/hardware_drivers) expected to work.
* ecm--ncm double dash (--) adds multiple drivers to one file, in this case we pull in most USB based drivers (you can add double dash multiple times for more than two drivers)
Some commonly used variants and why:
* _ipxe_ all native drivers, commonly used for usb based boot media or where iPXE is not used in a chainloaded manner.
* _undionly_ driver used for building chainable iPXE for pcbios platforms (not included in ipxe since UNDI stack can't be reliably kept and still having device available for possible native iPXE driver) use with .kpxe extension
* _snponly_ similar to undionly but for efi uses snp (Simple Network Protocol) or nii (Network Interface
* Identifier Protocol) provided by something else in EFI land, should only find and boot the specific NIC device it was chained from.
* _snp_ same as _snponly _but tries to boot all devices and not just the one it was chained via, this is also included in ipxe builds
* _tests_ the Linux test suite example: make bin-x86_64-linux/tests.linux && ./bin-x86_64-linux/tests.linux post on mailinglist with more examples
* _tap_ the Linux tap driver, use with .linux boot type

### Boot type
Determines what kind of header should be added to the binary and how entrypoints should be handled.
|extension|Valid platforms|Description|
|--|--|--|
|.pxe|pcbios|Headerless X86 assembly code, PXE- or NBP-booted, sometimes renamed to .0 to work on older DHCP/TFTP servers|
|.efi|efi|EFI executable|
|.kpxe|pcbios|Same as .pxe but will Keep the original UNDI stack/driver present. This is needed for undionly ref|
|.kkpxe|pcbios|Same as .kpxe but will not unload (Keep) the PXE base code. only use with buggy BIOSes|
|.lkrn|pcbios|Builds with kernel header similar to Linux so it can be started by many bootloaders|
|.iso|pcbios|Builds .lkrn and adds ISOLINUX to create CD-ROM image, can be started by many bootloaders|
|.hd|pcbios|Direct executable i386 code put on a harddisk image (32KB blocks)|
|.dsk|pcbios|Direct executable i386 code put on a floppy disk image (512 Byte blocks)|
|.pdsk|pcbios|Padded .dsk to work with loaders that requires exact size such as iLO|
|.usb|pcbios, efi|Same as .dsk for pcbios, in efi mode it's an 1440K image with partition and [driver].efi added as /efi/boot/boot[arch].efi, mostly used for making USB stick images|
|.rom|pcbios|File intended to be flashed into PCI-based NIC ROM|
|.mrom|pcbios|File intended to be flashed into PCI-based NIC ROM. See notes for ''.mrom''|
|.pcirom|pcbios|Same as .rom|
|.isarom|pcbios|File intended to be flashed into ISA-based NIC ROM, must be used with e.g. VirtualBox|
|.efidrv|efi|Driver for NIC which can be used by other EFI firmware|
|.efirom|efi|File intended to be flashed into NIC ROM for EFI|
|.linux|linux|Linux ELF executable, use for tests and tap drivers|

### Special targets
* _make_ Same as make all
* _make all_ Predefined list of most common targets and prints some helpfully suggestive message
* _make everything_ tries to build targets for multiple platforms
* _make vmware_ ROMs for VMware
* _make doc_ Same as make bin/doc
* _make [platform]/doc_ Builds doxygen documentation
* _make docview_ Tries to open doxygen documentation in browser

Ref: https://ipxe.org/appnote/buildtargets