# Symbols (page 4 of 26)
Previous: [SYMBOLS_p3.md](Agent-SYMBOLS_p3)

| Symbol | Kind | File:Line | Signature |
|--------|------|-----------|-----------|
| `PCI_HDR_TYPE_BRIDGE` | macro | [`headers/drivers/pci.h:47`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L47) | `#define PCI_HDR_TYPE_BRIDGE` |
| `PCI_HEADER_MULTIFUNC` | macro | [`headers/drivers/pci.h:45`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L45) | `#define PCI_HEADER_MULTIFUNC` |
| `PCI_HEADER_TYPE_MASK` | macro | [`headers/drivers/pci.h:46`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L46) | `#define PCI_HEADER_TYPE_MASK` |
| `PCI_MAX_BUS` | macro | [`headers/drivers/pci.h:15`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L15) | `#define PCI_MAX_BUS` |
| `PCI_MAX_DEV` | macro | [`headers/drivers/pci.h:16`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L16) | `#define PCI_MAX_DEV` |
| `PCI_MAX_FUNC` | macro | [`headers/drivers/pci.h:17`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L17) | `#define PCI_MAX_FUNC` |
| `PCI_PROGIF_XHCI` | macro | [`headers/drivers/pci.h:59`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L59) | `#define PCI_PROGIF_XHCI` |
| `PCI_REG_BAR0` | macro | [`headers/drivers/pci.h:25`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L25) | `#define PCI_REG_BAR0` |
| `PCI_REG_BAR_COUNT` | macro | [`headers/drivers/pci.h:29`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L29) | `#define PCI_REG_BAR_COUNT` |
| `PCI_REG_BRIDGE_SECONDARY` | macro | [`headers/drivers/pci.h:27`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L27) | `#define PCI_REG_BRIDGE_SECONDARY` |
| `PCI_REG_CAP_PTR` | macro | [`headers/drivers/pci.h:28`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L28) | `#define PCI_REG_CAP_PTR` |
| `PCI_REG_CARD_BUS` | macro | [`headers/drivers/pci.h:26`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L26) | `#define PCI_REG_CARD_BUS` |
| `PCI_REG_CLASS_PROGIF` | macro | [`headers/drivers/pci.h:23`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L23) | `#define PCI_REG_CLASS_PROGIF` |
| `PCI_REG_CLASS_REV` | macro | [`headers/drivers/pci.h:22`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L22) | `#define PCI_REG_CLASS_REV` |
| `PCI_REG_COMMAND` | macro | [`headers/drivers/pci.h:21`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L21) | `#define PCI_REG_COMMAND` |
| `PCI_REG_HEADER_TYPE` | macro | [`headers/drivers/pci.h:24`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L24) | `#define PCI_REG_HEADER_TYPE` |
| `PCI_REG_VENDOR_ID` | macro | [`headers/drivers/pci.h:20`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L20) | `#define PCI_REG_VENDOR_ID` |
| `PCI_SUBCLASS_PCI_BRIDGE` | macro | [`headers/drivers/pci.h:56`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L56) | `#define PCI_SUBCLASS_PCI_BRIDGE` |
| `PCI_SUBCLASS_XHCI` | macro | [`headers/drivers/pci.h:58`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L58) | `#define PCI_SUBCLASS_XHCI` |
| `pci_bar_base` | function | [`headers/drivers/pci.h:406`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L406) | `static inline unsigned long long pci_bar_base(unsigned bus, unsigned dev,         unsigned func, ...` |
| `pci_bar_count` | function | [`headers/drivers/pci.h:248`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L248) | `static inline unsigned pci_bar_count(unsigned bus, unsigned dev, unsigned func,         void (*ou...` |
| `pci_bar_ctz32` | function | [`headers/drivers/pci.h:284`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L284) | `static inline unsigned pci_bar_ctz32(unsigned val)` |
| `pci_bar_is_64bit` | function | [`headers/drivers/pci.h:274`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L274) | `static inline int pci_bar_is_64bit(unsigned bus, unsigned dev, unsigned func,         unsigned ba...` |
| `pci_bar_is_io` | function | [`headers/drivers/pci.h:263`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L263) | `static inline int pci_bar_is_io(unsigned bus, unsigned dev, unsigned func,         unsigned bar, ...` |
| `pci_bar_relocate` | function | [`headers/drivers/pci.h:382`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L382) | `static inline int pci_bar_relocate(unsigned bus, unsigned dev, unsigned func,         unsigned ba...` |
| `pci_bar_restore` | function | [`headers/drivers/pci.h:424`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L424) | `static inline void pci_bar_restore(unsigned bus, unsigned dev,         unsigned func, unsigned ba...` |
| `pci_bar_size` | function | [`headers/drivers/pci.h:346`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L346) | `static inline unsigned long long pci_bar_size(unsigned bus, unsigned dev,         unsigned func, ...` |
| `pci_bar_size_from_mask` | function | [`headers/drivers/pci.h:315`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L315) | `static inline unsigned long long pci_bar_size_from_mask(unsigned long long mask)` |
| `pci_bdf_t` | struct | [`headers/drivers/pci.h:71`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L71) | `` |
| `pci_cfg_read` | function | [`headers/drivers/pci.h:80`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L80) | `static inline unsigned pci_cfg_read(unsigned bus, unsigned dev,         unsigned func, unsigned r...` |
| `pci_cfg_read8` | function | [`headers/drivers/pci.h:100`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L100) | `static inline unsigned char pci_cfg_read8(unsigned bus, unsigned dev,         unsigned func, unsi...` |
| `pci_cfg_write` | function | [`headers/drivers/pci.h:90`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L90) | `static inline void pci_cfg_write(unsigned bus, unsigned dev,         unsigned func, unsigned reg,...` |
| `pci_cfg_write8` | function | [`headers/drivers/pci.h:109`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L109) | `static inline void pci_cfg_write8(unsigned bus, unsigned dev,         unsigned func, unsigned reg...` |
| `pci_find` | function | [`headers/drivers/pci.h:165`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L165) | `static inline int pci_find(unsigned vendor, unsigned device,         unsigned (*inl)(unsigned sho...` |
| `pci_find_class` | function | [`headers/drivers/pci.h:193`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L193) | `static inline int pci_find_class(pci_bdf_t *out,         unsigned cls, unsigned subclass, unsigne...` |
| `pci_is_multifunction` | function | [`headers/drivers/pci.h:152`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L152) | `static inline int pci_is_multifunction(unsigned bus, unsigned dev,         void (*outl)(unsigned ...` |
| `pci_present` | function | [`headers/drivers/pci.h:122`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L122) | `static inline int pci_present(unsigned bus, unsigned dev, unsigned func,         void (*outl)(uns...` |
| `xHCI` | function | [`headers/drivers/pci.h:134`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/pci.h#L134) | `* base class: an xHCI (0x0C/0x03/0x30) would look for class 0x03, and a PCI  * bridge (0x06/0x04)...` |
| `DRIVERS_USBBLK_H` | macro | [`headers/drivers/usbblk.h:11`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbblk.h#L11) | `#define DRIVERS_USBBLK_H` |
| `UBK_BLOCK_SIZE` | macro | [`headers/drivers/usbblk.h:14`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbblk.h#L14) | `#define UBK_BLOCK_SIZE` |
| `UBK_MAX_BLOCKS` | macro | [`headers/drivers/usbblk.h:15`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbblk.h#L15) | `#define UBK_MAX_BLOCKS` |
| `UBK_MAX_SECTORS` | macro | [`headers/drivers/usbblk.h:16`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbblk.h#L16) | `#define UBK_MAX_SECTORS` |
| `ubk_build_cbw` | function | [`headers/drivers/usbblk.h:52`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbblk.h#L52) | `void ubk_build_cbw(unsigned char *out, unsigned tag, unsigned long lba, unsigned blocks, int read, int data_len);` |
| `ubk_check_csw` | function | [`headers/drivers/usbblk.h:60`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbblk.h#L60) | `int ubk_check_csw(const unsigned char *csw, unsigned tag, unsigned expect_len);` |
| `ubk_counters` | function | [`headers/drivers/usbblk.h:46`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbblk.h#L46) | `void ubk_counters(ubk_counters_t *out);` |
| `ubk_counters_t` | struct | [`headers/drivers/usbblk.h:37`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbblk.h#L37) | `` |
| `ubk_init` | function | [`headers/drivers/usbblk.h:21`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbblk.h#L21) | `int ubk_init(void);` |
| `ubk_present` | function | [`headers/drivers/usbblk.h:24`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbblk.h#L24) | `int ubk_present(void);` |
| `ubk_read_sectors` | function | [`headers/drivers/usbblk.h:32`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbblk.h#L32) | `int ubk_read_sectors(unsigned long lba, unsigned count, void *buf);` |
| `ubk_sectors` | function | [`headers/drivers/usbblk.h:27`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbblk.h#L27) | `unsigned long ubk_sectors(void);` |
| `ubk_write_sectors` | function | [`headers/drivers/usbblk.h:33`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbblk.h#L33) | `int ubk_write_sectors(unsigned long lba, unsigned count, const void *buf);` |
| `DRIVERS_USBHID_H` | macro | [`headers/drivers/usbhid.h:12`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L12) | `#define DRIVERS_USBHID_H` |
| `HID_KBD_REPORT_LEN` | macro | [`headers/drivers/usbhid.h:29`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L29) | `#define HID_KBD_REPORT_LEN` |
| `HID_KBD_SLOTS` | macro | [`headers/drivers/usbhid.h:30`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L30) | `#define HID_KBD_SLOTS` |
| `HID_MODIFIER_BIT` | macro | [`headers/drivers/usbhid.h:17`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L17) | `#define HID_MODIFIER_BIT(n)` |
| `HID_MOD_LEFT_ALT` | macro | [`headers/drivers/usbhid.h:20`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L20) | `#define HID_MOD_LEFT_ALT` |
| `HID_MOD_LEFT_CTRL` | macro | [`headers/drivers/usbhid.h:18`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L18) | `#define HID_MOD_LEFT_CTRL` |
| `HID_MOD_LEFT_GUI` | macro | [`headers/drivers/usbhid.h:21`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L21) | `#define HID_MOD_LEFT_GUI` |
| `HID_MOD_LEFT_SHIFT` | macro | [`headers/drivers/usbhid.h:19`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L19) | `#define HID_MOD_LEFT_SHIFT` |
| `HID_MOD_RIGHT_ALT` | macro | [`headers/drivers/usbhid.h:24`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L24) | `#define HID_MOD_RIGHT_ALT` |
| `HID_MOD_RIGHT_CTRL` | macro | [`headers/drivers/usbhid.h:22`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L22) | `#define HID_MOD_RIGHT_CTRL` |
| `HID_MOD_RIGHT_GUI` | macro | [`headers/drivers/usbhid.h:25`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L25) | `#define HID_MOD_RIGHT_GUI` |
| `HID_MOD_RIGHT_SHIFT` | macro | [`headers/drivers/usbhid.h:23`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L23) | `#define HID_MOD_RIGHT_SHIFT` |
| `HID_MOUSE_BUTTON_MASK` | macro | [`headers/drivers/usbhid.h:37`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L37) | `#define HID_MOUSE_BUTTON_MASK` |
| `HID_MOUSE_REPORT_LEN` | macro | [`headers/drivers/usbhid.h:36`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L36) | `#define HID_MOUSE_REPORT_LEN` |
| `HID_PROTOCOL_BOOT` | macro | [`headers/drivers/usbhid.h:55`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L55) | `#define HID_PROTOCOL_BOOT` |
| `HID_REQ_SET_PROTOCOL` | macro | [`headers/drivers/usbhid.h:54`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L54) | `#define HID_REQ_SET_PROTOCOL` |
| `HID_USAGE_MAX` | macro | [`headers/drivers/usbhid.h:16`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L16) | `#define HID_USAGE_MAX` |
| `HID_USAGE_MIN` | macro | [`headers/drivers/usbhid.h:15`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L15) | `#define HID_USAGE_MIN` |
| `USBHID_MAX_REPORT_LEN` | macro | [`headers/drivers/usbhid.h:41`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L41) | `#define USBHID_MAX_REPORT_LEN` |
| `USBHID_PROTO_NONE` | macro | [`headers/drivers/usbhid.h:51`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L51) | `#define USBHID_PROTO_NONE` |
| `USBHID_TRUNCATED` | macro | [`headers/drivers/usbhid.h:46`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L46) | `#define USBHID_TRUNCATED` |
| `usbhid_counters` | function | [`headers/drivers/usbhid.h:116`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L116) | `void usbhid_counters(usbhid_counters_t *out);` |
| `usbhid_counters_t` | struct | [`headers/drivers/usbhid.h:108`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L108) | `` |
| `usbhid_init` | function | [`headers/drivers/usbhid.h:60`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L60) | `int usbhid_init(void);` |
| `usbhid_kbd_scancodes` | function | [`headers/drivers/usbhid.h:94`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L94) | `int usbhid_kbd_scancodes(const unsigned char prev[HID_KBD_REPORT_LEN], const unsigned char cur[HID_KBD_REPORT_LEN]...` |
| `usbhid_keyboard_present` | function | [`headers/drivers/usbhid.h:76`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L76) | `int usbhid_keyboard_present(void);` |
| `usbhid_mouse_decode` | function | [`headers/drivers/usbhid.h:102`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L102) | `void usbhid_mouse_decode(const unsigned char prev[HID_MOUSE_REPORT_LEN], const unsigned char...` |
| `usbhid_mouse_present` | function | [`headers/drivers/usbhid.h:79`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L79) | `int usbhid_mouse_present(void);` |
| `usbhid_poll` | function | [`headers/drivers/usbhid.h:71`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L71) | `int usbhid_poll(void);` |
| `usbhid_poll_keyboard` | function | [`headers/drivers/usbhid.h:64`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L64) | `int usbhid_poll_keyboard(void);` |
| `usbhid_poll_mouse` | function | [`headers/drivers/usbhid.h:68`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L68) | `int usbhid_poll_mouse(void);` |
| `usbhid_press_kbd_report` | function | [`headers/drivers/usbhid.h:84`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L84) | `int usbhid_press_kbd_report(const unsigned char report[HID_KBD_REPORT_LEN]);` |
| `usbhid_set1_from_usage` | function | [`headers/drivers/usbhid.h:127`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/usbhid.h#L127) | `int usbhid_set1_from_usage(unsigned usage, unsigned char *sc, int *e0);` |
| `DRIVERS_VIRTIO_BLK_H` | macro | [`headers/drivers/virtio_blk.h:9`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_blk.h#L9) | `#define DRIVERS_VIRTIO_BLK_H` |
| `vblk_init` | function | [`headers/drivers/virtio_blk.h:11`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_blk.h#L11) | `int vblk_init(void);` |
| `vblk_present` | function | [`headers/drivers/virtio_blk.h:12`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_blk.h#L12) | `int vblk_present(void);` |
| `vblk_read_sectors` | function | [`headers/drivers/virtio_blk.h:14`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_blk.h#L14) | `int vblk_read_sectors(unsigned lba, unsigned count, void *buf);` |
| `vblk_register_device` | function | [`headers/drivers/virtio_blk.h:18`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_blk.h#L18) | `void vblk_register_device(void);` |
| `vblk_sectors` | function | [`headers/drivers/virtio_blk.h:13`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_blk.h#L13) | `unsigned long vblk_sectors(void);` |
| `vblk_write_sectors` | function | [`headers/drivers/virtio_blk.h:15`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_blk.h#L15) | `int vblk_write_sectors(unsigned lba, unsigned count, const void *buf);` |
| `DRIVERS_VIRTIO_NET_H` | macro | [`headers/drivers/virtio_net.h:10`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_net.h#L10) | `#define DRIVERS_VIRTIO_NET_H` |
| `failure` | function | [`headers/drivers/virtio_net.h:22`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_net.h#L22) | `* 0 on failure (no device, oversize, or TX deadline expiry). Pads * short frames to 60 bytes like the rtl8139 path....` |
| `vnet_counters` | function | [`headers/drivers/virtio_net.h:37`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_net.h#L37) | `void vnet_counters(unsigned int *tx_frames, unsigned int *rx_frames);` |
| `vnet_get_mac` | function | [`headers/drivers/virtio_net.h:31`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_net.h#L31) | `void vnet_get_mac(unsigned char out[6]);` |
| `vnet_init` | function | [`headers/drivers/virtio_net.h:16`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_net.h#L16) | `int vnet_init(void);` |
| `vnet_iobase` | function | [`headers/drivers/virtio_net.h:34`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_net.h#L34) | `unsigned short vnet_iobase(void);` |
| `vnet_link_up` | function | [`headers/drivers/virtio_net.h:40`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_net.h#L40) | `int vnet_link_up(void);` |
| `vnet_poll` | function | [`headers/drivers/virtio_net.h:28`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_net.h#L28) | `void vnet_poll(void);` |
| `vnet_present` | function | [`headers/drivers/virtio_net.h:19`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/virtio_net.h#L19) | `int vnet_present(void);` |
| `DRIVERS_XHCI_H` | macro | [`headers/drivers/xhci.h:23`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L23) | `#define DRIVERS_XHCI_H` |
| `XHC_CAPLENGTH_MIN` | macro | [`headers/drivers/xhci.h:68`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L68) | `#define XHC_CAPLENGTH_MIN` |
| `XHC_CLASS_HID` | macro | [`headers/drivers/xhci.h:86`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L86) | `#define XHC_CLASS_HID` |
| `XHC_CLASS_MASS_STORAGE` | macro | [`headers/drivers/xhci.h:88`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L88) | `#define XHC_CLASS_MASS_STORAGE` |
| `XHC_CMD_BUDGET_MS` | macro | [`headers/drivers/xhci.h:62`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L62) | `#define XHC_CMD_BUDGET_MS` |
| `XHC_EP_BULK` | macro | [`headers/drivers/xhci.h:79`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L79) | `#define XHC_EP_BULK` |
| `XHC_EP_CONTROL` | macro | [`headers/drivers/xhci.h:77`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L77) | `#define XHC_EP_CONTROL` |
| `XHC_EP_DIR_IN` | macro | [`headers/drivers/xhci.h:83`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L83) | `#define XHC_EP_DIR_IN` |
| `XHC_EP_INDEX_LIMIT` | macro | [`headers/drivers/xhci.h:43`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L43) | `#define XHC_EP_INDEX_LIMIT` |
| `XHC_EP_INTERRUPT` | macro | [`headers/drivers/xhci.h:80`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L80) | `#define XHC_EP_INTERRUPT` |
| `XHC_EP_ISOCHRONOUS` | macro | [`headers/drivers/xhci.h:78`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L78) | `#define XHC_EP_ISOCHRONOUS` |
| `XHC_MAX_CONFIG_DESC` | macro | [`headers/drivers/xhci.h:51`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L51) | `#define XHC_MAX_CONFIG_DESC` |
| `XHC_MAX_DEVICES` | macro | [`headers/drivers/xhci.h:29`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L29) | `#define XHC_MAX_DEVICES` |
| `XHC_MAX_EPS` | macro | [`headers/drivers/xhci.h:38`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L38) | `#define XHC_MAX_EPS` |
| `XHC_MAX_PENDING` | macro | [`headers/drivers/xhci.h:47`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L47) | `#define XHC_MAX_PENDING` |
| `XHC_MAX_PORTS` | macro | [`headers/drivers/xhci.h:34`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L34) | `#define XHC_MAX_PORTS` |
| `XHC_PORT_BUDGET_MS` | macro | [`headers/drivers/xhci.h:64`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L64) | `#define XHC_PORT_BUDGET_MS` |
| `XHC_PROTOCOL_BULK_ONLY` | macro | [`headers/drivers/xhci.h:90`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L90) | `#define XHC_PROTOCOL_BULK_ONLY` |
| `XHC_RESET_BUDGET_MS` | macro | [`headers/drivers/xhci.h:61`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L61) | `#define XHC_RESET_BUDGET_MS` |
| `XHC_SPEED_FULL` | macro | [`headers/drivers/xhci.h:71`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L71) | `#define XHC_SPEED_FULL` |
| `XHC_SPEED_HIGH` | macro | [`headers/drivers/xhci.h:73`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L73) | `#define XHC_SPEED_HIGH` |
| `XHC_SPEED_LOW` | macro | [`headers/drivers/xhci.h:72`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L72) | `#define XHC_SPEED_LOW` |
| `XHC_SPEED_SUPER` | macro | [`headers/drivers/xhci.h:74`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L74) | `#define XHC_SPEED_SUPER` |
| `XHC_SUBCLASS_BOOT` | macro | [`headers/drivers/xhci.h:87`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L87) | `#define XHC_SUBCLASS_BOOT` |
| `XHC_SUBCLASS_SCSI` | macro | [`headers/drivers/xhci.h:89`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L89) | `#define XHC_SUBCLASS_SCSI` |
| `XHC_TRB_RING_TRBS` | macro | [`headers/drivers/xhci.h:56`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L56) | `#define XHC_TRB_RING_TRBS` |
| `XHC_XFER_BUDGET_MS` | macro | [`headers/drivers/xhci.h:63`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L63) | `#define XHC_XFER_BUDGET_MS` |
| `xhc_configure_endpoint` | function | [`headers/drivers/xhci.h:200`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L200) | `int xhc_configure_endpoint(int index, int ep_index, int ep_addr, int ep_type, int max_packet, int mult, int...` |
| `xhc_control` | function | [`headers/drivers/xhci.h:193`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L193) | `int xhc_control(int index, const unsigned char setup[8], void *data, unsigned len, int host_to_device);` |
| `xhc_counters` | function | [`headers/drivers/xhci.h:229`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L229) | `void xhc_counters(xhc_counters_t *out);` |
| `xhc_counters_t` | struct | [`headers/drivers/xhci.h:124`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L124) | `` |
| `xhc_dev_t` | struct | [`headers/drivers/xhci.h:115`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L115) | `` |
| `xhc_device_count` | function | [`headers/drivers/xhci.h:172`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L172) | `int xhc_device_count(void);` |
| `xhc_device_info` | function | [`headers/drivers/xhci.h:175`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L175) | `int xhc_device_info(int index, xhc_dev_t *out);` |
| `xhc_enumerate` | function | [`headers/drivers/xhci.h:165`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L165) | `int xhc_enumerate(int port);` |
| `xhc_enumerate_all` | function | [`headers/drivers/xhci.h:169`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L169) | `int xhc_enumerate_all(void);` |
| `xhc_iface_t` | struct | [`headers/drivers/xhci.h:94`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L94) | `` |
| `xhc_info` | function | [`headers/drivers/xhci.h:238`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L238) | `int xhc_info(unsigned *version, unsigned *slots, unsigned *ports, unsigned *caplength);` |
| `xhc_init` | function | [`headers/drivers/xhci.h:140`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L140) | `int xhc_init(void);` |
| `xhc_open_interface` | function | [`headers/drivers/xhci.h:186`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L186) | `int xhc_open_interface(int index, unsigned cls, unsigned sub, unsigned proto, xhc_iface_t *out);` |
| `xhc_poll` | function | [`headers/drivers/xhci.h:146`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L146) | `int xhc_poll(void);` |
| `xhc_poll_token` | function | [`headers/drivers/xhci.h:226`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L226) | `int xhc_poll_token(int token);` |
| `xhc_poll_token_limit` | function | [`headers/drivers/xhci.h:225`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L225) | `int xhc_poll_token_limit(int token, unsigned budget_ms);` |
| `xhc_port_count` | function | [`headers/drivers/xhci.h:150`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L150) | `int xhc_port_count(void);` |
| `xhc_port_reset` | function | [`headers/drivers/xhci.h:159`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L159) | `int xhc_port_reset(int port);` |
| `xhc_port_state` | function | [`headers/drivers/xhci.h:154`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L154) | `int xhc_port_state(int port, xhc_port_t *out);` |
| `xhc_port_t` | struct | [`headers/drivers/xhci.h:107`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L107) | `` |
| `xhc_probe_note` | function | [`headers/drivers/xhci.h:234`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L234) | `const char *xhc_probe_note(void);` |
| `xhc_reset_endpoint` | function | [`headers/drivers/xhci.h:216`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L216) | `int xhc_reset_endpoint(int index, int ep_index);` |
| `xhc_transfer` | function | [`headers/drivers/xhci.h:211`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L211) | `int xhc_transfer(int index, int ep_index, void *buf, unsigned len, int *got);` |
| `xhc_transfer_async` | function | [`headers/drivers/xhci.h:220`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/drivers/xhci.h#L220) | `int xhc_transfer_async(int index, int ep_index, void *buf, unsigned len);` |
| `EDITOR_H` | macro | [`headers/editor.h:2`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/editor.h#L2) | `#define EDITOR_H` |
| `shell_cmd_edit` | function | [`headers/editor.h:15`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/editor.h#L15) | `void shell_cmd_edit(int argc, char **argv);` |
| `EXT4_H` | macro | [`headers/ext4.h:2`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ext4.h#L2) | `#define EXT4_H` |
| `EXT4_LIST_CAP` | macro | [`headers/ext4.h:18`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ext4.h#L18) | `#define EXT4_LIST_CAP` |
| `EXT4_MAX_DEPTH` | macro | [`headers/ext4.h:17`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ext4.h#L17) | `#define EXT4_MAX_DEPTH` |
| `EXT4_NAME_MAX` | macro | [`headers/ext4.h:16`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ext4.h#L16) | `#define EXT4_NAME_MAX` |
| `EXT4_PATH_MAX` | macro | [`headers/ext4.h:19`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ext4.h#L19) | `#define EXT4_PATH_MAX` |
| `ext4_handle_t` | struct | [`headers/ext4.h:22`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ext4.h#L22) | `` |
| `ext4_list` | function | [`headers/ext4.h:35`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ext4.h#L35) | `int ext4_list(const char *imgpath, const char *dirpath, char names[][EXT4_NAME_MAX + 1], int *isdir, int cap);` |
| `ext4_vfs_close` | function | [`headers/ext4.h:45`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ext4.h#L45) | `int ext4_vfs_close(void *handle);` |
| `ext4_vfs_fstat` | function | [`headers/ext4.h:46`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ext4.h#L46) | `int ext4_vfs_fstat(void *handle, unsigned long *size_out);` |
| `ext4_vfs_open` | function | [`headers/ext4.h:40`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ext4.h#L40) | `int ext4_vfs_open(const char *path, int mode, void **handle);` |
| `ext4_vfs_ops` | variable | [`headers/ext4.h:55`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ext4.h#L55) | `extern const vfs_ops_t ext4_vfs_ops;` |
| `ext4_vfs_read` | function | [`headers/ext4.h:41`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ext4.h#L41) | `int ext4_vfs_read(void *handle, void *buf, unsigned long pos, unsigned long len);` |
| `ext4_vfs_truncate` | function | [`headers/ext4.h:47`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ext4.h#L47) | `int ext4_vfs_truncate(void *handle, unsigned long size);` |
| `ext4_vfs_write` | function | [`headers/ext4.h:43`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ext4.h#L43) | `int ext4_vfs_write(void *handle, const void *buf, unsigned long pos, unsigned long len);` |
| `first` | function | [`headers/ext4.h:50`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ext4.h#L50) | `* MBR 0x83 entry first (proven by a superblock read), then a magic * scan over 2048-aligned LBAs for superfloppy...` |
| `FAT32_CLUS_MAX` | macro | [`headers/fat32.h:19`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L19) | `#define FAT32_CLUS_MAX` |
| `FAT32_H` | macro | [`headers/fat32.h:2`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L2) | `#define FAT32_H` |
| `FAT32_LIST_CAP` | macro | [`headers/fat32.h:18`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L18) | `#define FAT32_LIST_CAP` |
| `FAT32_MAX_DEPTH` | macro | [`headers/fat32.h:17`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L17) | `#define FAT32_MAX_DEPTH` |
| `FAT32_NAME_MAX` | macro | [`headers/fat32.h:16`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L16) | `#define FAT32_NAME_MAX` |
| `fat32_handle_t` | struct | [`headers/fat32.h:25`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L25) | `` |
| `fat32_list` | function | [`headers/fat32.h:45`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L45) | `int fat32_list(const char *imgpath, const char *dirpath, char names[][FAT32_NAME_MAX], int *isdir, int cap);` |
| `fat32_vfs_close` | function | [`headers/fat32.h:63`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L63) | `int fat32_vfs_close(void *handle);` |
| `fat32_vfs_fstat` | function | [`headers/fat32.h:64`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L64) | `int fat32_vfs_fstat(void *handle, unsigned long *size_out);` |
| `fat32_vfs_open` | function | [`headers/fat32.h:58`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L58) | `int fat32_vfs_open(const char *path, int mode, void **handle);` |
| `fat32_vfs_ops` | variable | [`headers/fat32.h:67`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L67) | `extern const vfs_ops_t fat32_vfs_ops;` |
| `fat32_vfs_read` | function | [`headers/fat32.h:59`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L59) | `int fat32_vfs_read(void *handle, void *buf, unsigned long pos, unsigned long len);` |
| `fat32_vfs_truncate` | function | [`headers/fat32.h:65`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L65) | `int fat32_vfs_truncate(void *handle, unsigned long size);` |
| `fat32_vfs_write` | function | [`headers/fat32.h:61`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L61) | `int fat32_vfs_write(void *handle, const void *buf, unsigned long pos, unsigned long len);` |
| `fat_dev_base` | function | [`headers/fat32.h:54`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L54) | `long fat_dev_base(void);` |
| `file` | function | [`headers/fat32.h:6`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fat32.h#L6) | `* * A FAT32 disk image stored as a regular file (built on the host with * mkfs.vfat, packed into minifs.bin) is...` |
| `FSIMG_H` | macro | [`headers/fsimg.h:2`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fsimg.h#L2) | `#define FSIMG_H` |
| `fsimg_open_dev` | function | [`headers/fsimg.h:27`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fsimg.h#L27) | `int fsimg_open_dev(unsigned long base_lba, unsigned long nsec, fsimg_t *img);` |
| `fsimg_open_file` | function | [`headers/fsimg.h:23`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fsimg.h#L23) | `int fsimg_open_file(const char *resolved, fsimg_t *img);` |
| `fsimg_read` | function | [`headers/fsimg.h:32`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fsimg.h#L32) | `int fsimg_read(const fsimg_t *img, unsigned long off, void *buf, unsigned long len);` |
| `fsimg_split` | function | [`headers/fsimg.h:40`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fsimg.h#L40) | `int fsimg_split(const char *path, char *left, unsigned llen, char *right, unsigned rlen);` |
| `fsimg_t` | struct | [`headers/fsimg.h:13`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/fsimg.h#L13) | `` |
| `FUTEX_BUCKETS` | macro | [`headers/futex.h:51`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L51) | `#define FUTEX_BUCKETS` |
| `FUTEX_BUCKET_MASK` | macro | [`headers/futex.h:52`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L52) | `#define FUTEX_BUCKET_MASK` |
| `FUTEX_CLOCK_REALTIME` | function | [`headers/futex.h:96`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L96) | `* FUTEX_CLOCK_REALTIME (it only selects the clock of a BITSET deadline). * Returns -1 for anything unserved...` |
| `FUTEX_H` | macro | [`headers/futex.h:2`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L2) | `#define FUTEX_H` |
| `FUTEX_HASH_GOLDEN` | macro | [`headers/futex.h:53`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L53) | `#define FUTEX_HASH_GOLDEN` |
| `FUTEX_NOMATCH` | macro | [`headers/futex.h:56`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L56) | `#define FUTEX_NOMATCH` |
| `FUTEX_NOPROC` | macro | [`headers/futex.h:57`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L57) | `#define FUTEX_NOPROC` |
| `FUTEX_NS_PER_S` | macro | [`headers/futex.h:74`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L74) | `#define FUTEX_NS_PER_S` |
| `FUTEX_NS_PER_US` | macro | [`headers/futex.h:73`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L73) | `#define FUTEX_NS_PER_US` |
| `FUTEX_OK` | macro | [`headers/futex.h:55`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L55) | `#define FUTEX_OK` |
| `FUTEX_TIMEOUT_FOREVER` | macro | [`headers/futex.h:78`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L78) | `#define FUTEX_TIMEOUT_FOREVER` |
| `FUTEX_TIMEOUT_INVALID` | macro | [`headers/futex.h:77`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L77) | `#define FUTEX_TIMEOUT_INVALID` |
| `FUTEX_US_PER_S` | macro | [`headers/futex.h:72`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L72) | `#define FUTEX_US_PER_S` |
| `FUTEX_WAKE_ALL` | macro | [`headers/futex.h:58`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L58) | `#define FUTEX_WAKE_ALL` |
| `LINUX_FUTEX_BITSET_MATCH_ANY` | macro | [`headers/futex.h:71`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L71) | `#define LINUX_FUTEX_BITSET_MATCH_ANY` |
| `LINUX_FUTEX_CLOCK_REALTIME` | macro | [`headers/futex.h:70`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L70) | `#define LINUX_FUTEX_CLOCK_REALTIME` |
| `LINUX_FUTEX_PRIVATE_FLAG` | macro | [`headers/futex.h:69`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L69) | `#define LINUX_FUTEX_PRIVATE_FLAG` |
| `LINUX_FUTEX_WAIT` | macro | [`headers/futex.h:65`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L65) | `#define LINUX_FUTEX_WAIT` |
| `LINUX_FUTEX_WAIT_BITSET` | macro | [`headers/futex.h:67`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L67) | `#define LINUX_FUTEX_WAIT_BITSET` |
| `LINUX_FUTEX_WAKE` | macro | [`headers/futex.h:66`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L66) | `#define LINUX_FUTEX_WAKE` |
| `LINUX_FUTEX_WAKE_BITSET` | macro | [`headers/futex.h:68`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L68) | `#define LINUX_FUTEX_WAKE_BITSET` |
| `futex_bucket_t` | struct | [`headers/futex.h:80`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L80) | `` |
| `futex_forget` | function | [`headers/futex.h:91`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L91) | `void futex_forget(int pid);` |
| `futex_init` | function | [`headers/futex.h:86`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L86) | `void futex_init(void);` |
| `futex_linux_cmd` | function | [`headers/futex.h:100`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L100) | `int futex_linux_cmd(long op);` |
| `futex_timeout_remaining_us` | function | [`headers/futex.h:107`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L107) | `long futex_timeout_remaining_us(int cmd, long sec, long nsec, unsigned long now_us);` |
| `futex_wait` | function | [`headers/futex.h:87`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L87) | `long futex_wait(unsigned long uaddr, int val);` |
| `futex_wake` | function | [`headers/futex.h:88`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/futex.h#L88) | `long futex_wake(unsigned long uaddr, int n);` |
| `HTTPD_ERR_BOUND` | macro | [`headers/httpd.h:21`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/httpd.h#L21) | `#define HTTPD_ERR_BOUND` |
| `HTTPD_ERR_METHOD` | macro | [`headers/httpd.h:22`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/httpd.h#L22) | `#define HTTPD_ERR_METHOD` |
| `HTTPD_ERR_PATH` | macro | [`headers/httpd.h:23`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/httpd.h#L23) | `#define HTTPD_ERR_PATH` |
| `HTTPD_ERR_VERSION` | macro | [`headers/httpd.h:24`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/httpd.h#L24) | `#define HTTPD_ERR_VERSION` |
| `HTTPD_H` | macro | [`headers/httpd.h:15`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/httpd.h#L15) | `#define HTTPD_H` |
| `HTTPD_HEAD_MAX` | macro | [`headers/httpd.h:19`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/httpd.h#L19) | `#define HTTPD_HEAD_MAX` |
| `HTTPD_MAX_PATH` | macro | [`headers/httpd.h:17`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/httpd.h#L17) | `#define HTTPD_MAX_PATH` |
| `HTTPD_MAX_REQ` | macro | [`headers/httpd.h:18`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/httpd.h#L18) | `#define HTTPD_MAX_REQ` |
| `httpd_ctype` | function | [`headers/httpd.h:28`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/httpd.h#L28) | `static inline const char *httpd_ctype(const char *path)` |
| `httpd_header` | function | [`headers/httpd.h:121`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/httpd.h#L121) | `static inline int httpd_header(int code, const char *reason,         const char *ctype, unsigned ...` |
| `IDE_CMD_FLUSH` | macro | [`headers/ide.h:35`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L35) | `#define IDE_CMD_FLUSH` |
| `IDE_CMD_IDENTIFY` | macro | [`headers/ide.h:34`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L34) | `#define IDE_CMD_IDENTIFY` |
| `IDE_CMD_READ` | macro | [`headers/ide.h:32`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L32) | `#define IDE_CMD_READ` |
| `IDE_CMD_WRITE` | macro | [`headers/ide.h:33`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L33) | `#define IDE_CMD_WRITE` |
| `IDE_DRIVE_LBA` | macro | [`headers/ide.h:38`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L38) | `#define IDE_DRIVE_LBA` |
| `IDE_DRIVE_MASTER` | macro | [`headers/ide.h:39`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L39) | `#define IDE_DRIVE_MASTER` |
| `IDE_DRIVE_SLAVE` | macro | [`headers/ide.h:40`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L40) | `#define IDE_DRIVE_SLAVE` |
| `IDE_H` | macro | [`headers/ide.h:2`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L2) | `#define IDE_H` |
| `IDE_PRIMARY_BASE` | macro | [`headers/ide.h:9`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L9) | `#define IDE_PRIMARY_BASE` |
| `IDE_PRIMARY_CTRL` | macro | [`headers/ide.h:10`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L10) | `#define IDE_PRIMARY_CTRL` |
| `IDE_REG_ALTSTATUS` | macro | [`headers/ide.h:21`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L21) | `#define IDE_REG_ALTSTATUS` |
| `IDE_REG_DATA` | macro | [`headers/ide.h:13`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L13) | `#define IDE_REG_DATA` |
| `IDE_REG_DRIVE` | macro | [`headers/ide.h:19`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L19) | `#define IDE_REG_DRIVE` |
| `IDE_REG_ERROR` | macro | [`headers/ide.h:14`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L14) | `#define IDE_REG_ERROR` |
| `IDE_REG_LBA_HI` | macro | [`headers/ide.h:18`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L18) | `#define IDE_REG_LBA_HI` |
| `IDE_REG_LBA_LO` | macro | [`headers/ide.h:16`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L16) | `#define IDE_REG_LBA_LO` |
| `IDE_REG_LBA_MID` | macro | [`headers/ide.h:17`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L17) | `#define IDE_REG_LBA_MID` |
| `IDE_REG_SECCOUNT` | macro | [`headers/ide.h:15`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L15) | `#define IDE_REG_SECCOUNT` |
| `IDE_REG_STATUS` | macro | [`headers/ide.h:20`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L20) | `#define IDE_REG_STATUS` |
| `IDE_SECTOR_SIZE` | macro | [`headers/ide.h:46`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L46) | `#define IDE_SECTOR_SIZE` |
| `IDE_STATUS_BSY` | macro | [`headers/ide.h:29`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L29) | `#define IDE_STATUS_BSY` |
| `IDE_STATUS_DF` | macro | [`headers/ide.h:27`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L27) | `#define IDE_STATUS_DF` |
| `IDE_STATUS_DRQ` | macro | [`headers/ide.h:25`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L25) | `#define IDE_STATUS_DRQ` |
| `IDE_STATUS_ERR` | macro | [`headers/ide.h:24`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L24) | `#define IDE_STATUS_ERR` |
| `IDE_STATUS_RDY` | macro | [`headers/ide.h:28`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L28) | `#define IDE_STATUS_RDY` |
| `IDE_STATUS_SRV` | macro | [`headers/ide.h:26`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L26) | `#define IDE_STATUS_SRV` |
| `IDE_TIMEOUT` | macro | [`headers/ide.h:43`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L43) | `#define IDE_TIMEOUT` |
| `ide_init` | function | [`headers/ide.h:49`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L49) | `void ide_init(void);` |
| `ide_present` | function | [`headers/ide.h:64`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L64) | `int ide_present(void);` |
| `ide_read_sector` | function | [`headers/ide.h:57`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L57) | `int ide_read_sector(unsigned int lba, void *buf);` |
| `ide_read_sectors` | function | [`headers/ide.h:53`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L53) | `int ide_read_sectors(unsigned int lba, unsigned int count, void *buf);` |
| `ide_register_device` | function | [`headers/ide.h:68`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L68) | `void ide_register_device(void);` |
| `ide_total_sectors` | function | [`headers/ide.h:61`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L61) | `unsigned int ide_total_sectors(void);` |
| `ide_write_sector` | function | [`headers/ide.h:58`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L58) | `int ide_write_sector(unsigned int lba, const void *buf);` |
| `ide_write_sectors` | function | [`headers/ide.h:54`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/ide.h#L54) | `int ide_write_sectors(unsigned int lba, unsigned int count, const void *buf);` |
| `ALIGN_UP` | macro | [`headers/kernel.h:20`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L20) | `#define ALIGN_UP(x, a)` |
| `C` | function | [`headers/kernel.h:887`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L887) | `* it with pointer subtraction in C (undefined behaviour). The value is  * a link-time difference,...` |
| `DEV_MMIO_VBASE` | macro | [`headers/kernel.h:210`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L210) | `#define DEV_MMIO_VBASE` |
| `EBADF` | macro | [`headers/kernel.h:495`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L495) | `#define EBADF` |
| `EFAULT` | macro | [`headers/kernel.h:4`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L4) | `#define EFAULT` |
| `EFBIG` | macro | [`headers/kernel.h:500`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L500) | `#define EFBIG` |
| `EINVAL` | macro | [`headers/kernel.h:499`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L499) | `#define EINVAL` |
| `EIO` | macro | [`headers/kernel.h:494`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L494) | `#define EIO` |
| `EISDIR` | macro | [`headers/kernel.h:498`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L498) | `#define EISDIR` |
| `EI_NIDENT` | macro | [`headers/kernel.h:714`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L714) | `#define EI_NIDENT` |
| `ENAMETOOLONG` | macro | [`headers/kernel.h:503`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L503) | `#define ENAMETOOLONG` |
| `ENOENT` | macro | [`headers/kernel.h:493`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L493) | `#define ENOENT` |
| `ENOMEM` | macro | [`headers/kernel.h:496`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L496) | `#define ENOMEM` |
| `ENOSPC` | macro | [`headers/kernel.h:501`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L501) | `#define ENOSPC` |
| `ENOTDIR` | macro | [`headers/kernel.h:497`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L497) | `#define ENOTDIR` |
| `EOF` | macro | [`headers/kernel.h:459`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L459) | `#define EOF` |
| `ESPIPE` | macro | [`headers/kernel.h:502`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L502) | `#define ESPIPE` |
| `ETREL_TRUSTED_DIR` | macro | [`headers/kernel.h:313`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L313) | `#define ETREL_TRUSTED_DIR` |
| `ETREL_TRUSTED_LEN` | macro | [`headers/kernel.h:314`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L314) | `#define ETREL_TRUSTED_LEN` |
| `ET_DYN` | macro | [`headers/kernel.h:741`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L741) | `#define ET_DYN` |
| `ET_EXEC` | macro | [`headers/kernel.h:740`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L740) | `#define ET_EXEC` |
| `ET_REL` | macro | [`headers/kernel.h:739`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L739) | `#define ET_REL` |
| `Elf64_Addr` | type_alias | [`headers/kernel.h:715`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L715) | `typedef unsigned long long Elf64_Addr;` |
| `Elf64_Ehdr` | struct | [`headers/kernel.h:722`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L722) | `` |
| `Elf64_Half` | type_alias | [`headers/kernel.h:718`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L718) | `typedef unsigned short Elf64_Half;` |
| `Elf64_Off` | type_alias | [`headers/kernel.h:716`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L716) | `typedef unsigned long long Elf64_Off;` |
| `Elf64_Sxword` | type_alias | [`headers/kernel.h:720`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L720) | `typedef long long Elf64_Sxword;` |
| `Elf64_Word` | type_alias | [`headers/kernel.h:717`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L717) | `typedef unsigned int Elf64_Word;` |
| `Elf64_Xword` | type_alias | [`headers/kernel.h:719`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L719) | `typedef unsigned long long Elf64_Xword;` |
| `HEAP_BASE` | macro | [`headers/kernel.h:204`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L204) | `#define HEAP_BASE` |
| `HEAP_SIZE` | macro | [`headers/kernel.h:205`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L205) | `#define HEAP_SIZE` |
| `KERNEL_H` | macro | [`headers/kernel.h:2`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L2) | `#define KERNEL_H` |
| `KEVENT_MAX` | macro | [`headers/kernel.h:865`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L865) | `#define KEVENT_MAX` |
| `KEY_ARR_DOWN` | macro | [`headers/kernel.h:151`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L151) | `#define KEY_ARR_DOWN` |
| `KEY_ARR_LEFT` | macro | [`headers/kernel.h:153`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L153) | `#define KEY_ARR_LEFT` |
| `KEY_ARR_RIGHT` | macro | [`headers/kernel.h:152`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L152) | `#define KEY_ARR_RIGHT` |
| `KEY_ARR_UP` | macro | [`headers/kernel.h:150`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L150) | `#define KEY_ARR_UP` |
| `KEY_BACKSPACE` | macro | [`headers/kernel.h:138`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L138) | `#define KEY_BACKSPACE` |
| `KEY_CAPS` | macro | [`headers/kernel.h:142`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L142) | `#define KEY_CAPS` |
| `KEY_CSI` | macro | [`headers/kernel.h:149`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L149) | `#define KEY_CSI` |
| `KEY_DOWN` | macro | [`headers/kernel.h:145`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L145) | `#define KEY_DOWN` |
| `KEY_E0` | macro | [`headers/kernel.h:143`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L143) | `#define KEY_E0` |
| `KEY_END` | macro | [`headers/kernel.h:168`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L168) | `#define KEY_END` |
| `KEY_END_SEQ` | macro | [`headers/kernel.h:155`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L155) | `#define KEY_END_SEQ` |
| `KEY_ENTER` | macro | [`headers/kernel.h:139`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L139) | `#define KEY_ENTER` |
| `KEY_ESC` | macro | [`headers/kernel.h:148`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L148) | `#define KEY_ESC` |
| `KEY_F11` | macro | [`headers/kernel.h:163`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L163) | `#define KEY_F11` |
| `KEY_F5` | macro | [`headers/kernel.h:162`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L162) | `#define KEY_F5` |
| `KEY_HOME` | macro | [`headers/kernel.h:167`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L167) | `#define KEY_HOME` |
| `KEY_HOME_SEQ` | macro | [`headers/kernel.h:154`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L154) | `#define KEY_HOME_SEQ` |
| `KEY_LALT` | macro | [`headers/kernel.h:165`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L165) | `#define KEY_LALT` |
| `KEY_LCTRL` | macro | [`headers/kernel.h:160`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L160) | `#define KEY_LCTRL` |
| `KEY_LEFT` | macro | [`headers/kernel.h:158`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L158) | `#define KEY_LEFT` |
| `KEY_LSHIFT` | macro | [`headers/kernel.h:140`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L140) | `#define KEY_LSHIFT` |
| `KEY_PGDN` | macro | [`headers/kernel.h:147`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L147) | `#define KEY_PGDN` |
| `KEY_PGDN_SEQ` | macro | [`headers/kernel.h:157`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L157) | `#define KEY_PGDN_SEQ` |
| `KEY_PGUP` | macro | [`headers/kernel.h:146`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L146) | `#define KEY_PGUP` |
| `KEY_PGUP_SEQ` | macro | [`headers/kernel.h:156`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L156) | `#define KEY_PGUP_SEQ` |
| `KEY_RALT` | macro | [`headers/kernel.h:166`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L166) | `#define KEY_RALT` |
| `KEY_RCTRL` | macro | [`headers/kernel.h:161`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L161) | `#define KEY_RCTRL` |
| `KEY_RIGHT` | macro | [`headers/kernel.h:159`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L159) | `#define KEY_RIGHT` |
| `KEY_RSHIFT` | macro | [`headers/kernel.h:141`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L141) | `#define KEY_RSHIFT` |
| `KEY_SUPER_L` | macro | [`headers/kernel.h:170`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L170) | `#define KEY_SUPER_L` |
| `KEY_SUPER_R` | macro | [`headers/kernel.h:171`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L171) | `#define KEY_SUPER_R` |
| `KEY_TAB` | macro | [`headers/kernel.h:169`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L169) | `#define KEY_TAB` |
| `KEY_TILDE` | macro | [`headers/kernel.h:164`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L164) | `#define KEY_TILDE` |
| `KEY_UP` | macro | [`headers/kernel.h:144`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L144) | `#define KEY_UP` |
| `KFD_MAX` | macro | [`headers/kernel.h:829`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L829) | `#define KFD_MAX` |
| `KFILE` | struct | [`headers/kernel.h:461`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L461) | `` |
| `KMALLOC_PAGE` | macro | [`headers/kernel.h:220`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L220) | `#define KMALLOC_PAGE` |
| `KPROG_MAX` | macro | [`headers/kernel.h:609`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L609) | `#define KPROG_MAX` |
| `KProg` | struct | [`headers/kernel.h:616`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L616) | `` |
| `KSYM_MAX` | macro | [`headers/kernel.h:608`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L608) | `#define KSYM_MAX` |
| `KSym` | struct | [`headers/kernel.h:611`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L611) | `` |
| `LDSO_REGION_BASE` | macro | [`headers/kernel.h:194`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L194) | `#define LDSO_REGION_BASE` |
| `LDSO_REGION_END` | macro | [`headers/kernel.h:196`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L196) | `#define LDSO_REGION_END` |
| `LDSO_REGION_SIZE` | macro | [`headers/kernel.h:195`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L195) | `#define LDSO_REGION_SIZE` |
| `LINUX_PROT_EXEC` | macro | [`headers/kernel.h:788`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L788) | `#define LINUX_PROT_EXEC` |
| `LINUX_PROT_READ` | macro | [`headers/kernel.h:786`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L786) | `#define LINUX_PROT_READ` |
| `LINUX_PROT_WRITE` | macro | [`headers/kernel.h:787`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L787) | `#define LINUX_PROT_WRITE` |
| `PCI_MMIO_SIZE` | macro | [`headers/kernel.h:211`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L211) | `#define PCI_MMIO_SIZE` |
| `PORT_IO_DEFINED` | macro | [`headers/kernel.h:22`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L22) | `#define PORT_IO_DEFINED` |
| `PTE_DEMAND` | macro | [`headers/kernel.h:782`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L782) | `#define PTE_DEMAND` |
| `PTE_DEMAND_EXEC` | macro | [`headers/kernel.h:785`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L785) | `#define PTE_DEMAND_EXEC` |
| `PTE_DEMAND_READ` | macro | [`headers/kernel.h:783`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L783) | `#define PTE_DEMAND_READ` |
| `PTE_DEMAND_WRITE` | macro | [`headers/kernel.h:784`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L784) | `#define PTE_DEMAND_WRITE` |
| `RAMDISK_FNAME_LEN` | macro | [`headers/kernel.h:270`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L270) | `#define RAMDISK_FNAME_LEN` |
| `RAMDISK_FNAME_LEN` | function | [`headers/kernel.h:286`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L286) | `* RAMDISK_FNAME_LEN (fs_resolve guarantees it);` |
| `RAMDISK_MAX_FILES` | macro | [`headers/kernel.h:269`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L269) | `#define RAMDISK_MAX_FILES` |
| `RDFile` | struct | [`headers/kernel.h:272`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L272) | `` |
| `RD_DATA_MAX` | macro | [`headers/kernel.h:296`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L296) | `#define RD_DATA_MAX` |
| `SYS_KSTK_BASE` | macro | [`headers/kernel.h:202`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L202) | `#define SYS_KSTK_BASE` |
| `SYS_KSTK_TOP` | macro | [`headers/kernel.h:201`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L201) | `#define SYS_KSTK_TOP` |
| `USER_BRK_END` | macro | [`headers/kernel.h:190`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L190) | `#define USER_BRK_END` |
| `USER_HEAP_CEIL` | macro | [`headers/kernel.h:748`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L748) | `#define USER_HEAP_CEIL` |
| `USER_LOAD_BASE` | macro | [`headers/kernel.h:185`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L185) | `#define USER_LOAD_BASE` |
| `USER_LOAD_END` | macro | [`headers/kernel.h:186`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L186) | `#define USER_LOAD_END` |
| `USER_STACK_BASE` | macro | [`headers/kernel.h:189`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L189) | `#define USER_STACK_BASE` |
| `USER_STACK_SIZE` | macro | [`headers/kernel.h:187`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L187) | `#define USER_STACK_SIZE` |
| `USER_STACK_TOP` | macro | [`headers/kernel.h:188`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L188) | `#define USER_STACK_TOP` |
| `VFS_DRIVER_LEN` | macro | [`headers/kernel.h:412`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L412) | `#define VFS_DRIVER_LEN` |
| `VFS_MAX_MOUNTS` | macro | [`headers/kernel.h:410`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L410) | `#define VFS_MAX_MOUNTS` |
| `VFS_NAME_MAX` | macro | [`headers/kernel.h:373`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L373) | `#define VFS_NAME_MAX` |
| `VFS_PREFIX_LEN` | macro | [`headers/kernel.h:411`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L411) | `#define VFS_PREFIX_LEN` |
| `VGA_BASE` | macro | [`headers/kernel.h:90`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L90) | `#define VGA_BASE` |
| `VGA_COLS` | macro | [`headers/kernel.h:91`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L91) | `#define VGA_COLS` |
| `VGA_ROWS` | macro | [`headers/kernel.h:92`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L92) | `#define VGA_ROWS` |
| `block_init` | function | [`headers/kernel.h:924`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L924) | `void block_init(void);` |
| `block_read` | function | [`headers/kernel.h:925`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L925) | `int block_read(unsigned int block_num, void *buf);` |
| `block_read_multi` | function | [`headers/kernel.h:927`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L927) | `int block_read_multi(unsigned int block_num, unsigned int count, void *buf);` |
| `block_total` | function | [`headers/kernel.h:929`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L929) | `unsigned int block_total(void);` |
| `block_write` | function | [`headers/kernel.h:926`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L926) | `int block_write(unsigned int block_num, const void *buf);` |
| `block_write_multi` | function | [`headers/kernel.h:928`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L928) | `int block_write_multi(unsigned int block_num, unsigned int count, const void *buf);` |
| `bootlog_mark` | function | [`headers/kernel.h:901`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L901) | `void bootlog_mark(const char *name);` |
| `bootlog_report` | function | [`headers/kernel.h:902`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L902) | `void bootlog_report(void);` |
| `clip_clear` | function | [`headers/kernel.h:597`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L597) | `void clip_clear(void);` |
| `clip_get` | function | [`headers/kernel.h:596`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L596) | `int clip_get(char *out, unsigned long cap);` |
| `clip_len_get` | function | [`headers/kernel.h:598`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L598) | `int clip_len_get(void);` |
| `clip_set` | function | [`headers/kernel.h:595`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L595) | `int clip_set(const char *data, unsigned long len);` |
| `console_getc` | function | [`headers/kernel.h:574`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L574) | `int console_getc(void);` |
| `console_lock` | variable | [`headers/kernel.h:105`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L105) | `extern spinlock_t console_lock;` |
| `console_peek` | function | [`headers/kernel.h:575`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L575) | `int console_peek(void);` |
| `console_stdin_active` | function | [`headers/kernel.h:588`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L588) | `int console_stdin_active(void);` |
| `console_stdin_clear` | function | [`headers/kernel.h:587`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L587) | `void console_stdin_clear(void);` |
| `console_stdin_push` | function | [`headers/kernel.h:586`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L586) | `int console_stdin_push(const char *data, unsigned long len);` |
| `cow_drop_ref` | function | [`headers/kernel.h:795`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L795) | `int cow_drop_ref(unsigned long phys);` |
| `cow_page_shared` | function | [`headers/kernel.h:815`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L815) | `int cow_page_shared(unsigned long phys);` |
| `cow_release_window` | function | [`headers/kernel.h:813`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L813) | `void cow_release_window(unsigned long cr3);` |
| `cow_resolve` | function | [`headers/kernel.h:811`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L811) | `int cow_resolve(unsigned long cr3, unsigned long va);` |
| `cow_shared` | function | [`headers/kernel.h:814`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L814) | `int cow_shared(void);` |
| `desktop_launch` | function | [`headers/kernel.h:662`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L662) | `void desktop_launch(const char *cmd);` |
| `dlmalloc_calloc` | function | [`headers/kernel.h:233`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L233) | `void *dlmalloc_calloc(unsigned long nmemb, unsigned long size);` |
| `dlmalloc_free` | function | [`headers/kernel.h:232`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L232) | `void dlmalloc_free(void *ptr);` |
| `dlmalloc_init` | function | [`headers/kernel.h:226`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L226) | `void dlmalloc_init(unsigned long size);` |
| `dlmalloc_malloc` | function | [`headers/kernel.h:230`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L230) | `void *dlmalloc_malloc(unsigned long size);` |
| `dlmalloc_memalign` | function | [`headers/kernel.h:231`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L231) | `void *dlmalloc_memalign(unsigned long align, unsigned long size);` |
| `dlmalloc_realloc` | function | [`headers/kernel.h:234`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L234) | `void *dlmalloc_realloc(void *ptr, unsigned long size);` |
| `dlmalloc_usage` | function | [`headers/kernel.h:236`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L236) | `void dlmalloc_usage(unsigned long *used, unsigned long *free_b, unsigned long *arena);` |
| `elf_load` | function | [`headers/kernel.h:750`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L750) | `void *elf_load(void *data, unsigned size, void **base_out);` |
| `elf_wants_process` | function | [`headers/kernel.h:752`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L752) | `int elf_wants_process(const void *data, unsigned size);` |
| `exec_exit_code` | variable | [`headers/kernel.h:654`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L654) | `extern int exec_exit_code;` |
| `exec_return` | variable | [`headers/kernel.h:653`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L653) | `extern kjmpbuf exec_return;` |
| `fault` | function | [`headers/kernel.h:808`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L808) | `* fixes one write fault (0 = resume), cow_release_window drops a * dying window's shares ahead of pt_free_user. */...` |
| `fd_lock` | variable | [`headers/kernel.h:848`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L848) | `extern spinlock_t fd_lock;` |
| `fd_lock` | function | [`headers/kernel.h:873`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L873) | `* fd_lock (never nested, never held across yields);` |
| `file_operations` | type_alias | [`headers/kernel.h:405`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L405) | `typedef vfs_ops_t file_operations;` |
| `fs_cwd` | variable | [`headers/kernel.h:425`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L425) | `extern char fs_cwd[];` |
| `fs_dir_exists` | function | [`headers/kernel.h:303`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L303) | `int fs_dir_exists(const char *dir);` |
| `fs_is_dir` | function | [`headers/kernel.h:304`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L304) | `int fs_is_dir(const char *resolved);` |
| `fs_lock` | variable | [`headers/kernel.h:875`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L875) | `extern spinlock_t fs_lock;` |
| `fs_rename` | function | [`headers/kernel.h:508`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L508) | `int fs_rename(const char *oldr, const char *newr);` |
| `fs_resolve` | function | [`headers/kernel.h:302`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L302) | `int fs_resolve(const char *path, char *out, unsigned cap);` |
| `g_brk` | variable | [`headers/kernel.h:707`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L707) | `extern unsigned long g_brk;` |
| `g_brk_limit` | variable | [`headers/kernel.h:708`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L708) | `extern unsigned long g_brk_limit;` |
| `ide_init` | function | [`headers/kernel.h:915`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L915) | `void ide_init(void);` |
| `ide_present` | function | [`headers/kernel.h:921`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L921) | `int ide_present(void);` |
| `ide_read_sector` | function | [`headers/kernel.h:918`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L918) | `int ide_read_sector(unsigned int lba, void *buf);` |
| `ide_read_sectors` | function | [`headers/kernel.h:916`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L916) | `int ide_read_sectors(unsigned int lba, unsigned int count, void *buf);` |
| `ide_total_sectors` | function | [`headers/kernel.h:920`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L920) | `unsigned int ide_total_sectors(void);` |
| `ide_write_sector` | function | [`headers/kernel.h:919`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L919) | `int ide_write_sector(unsigned int lba, const void *buf);` |
| `ide_write_sectors` | function | [`headers/kernel.h:917`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L917) | `int ide_write_sectors(unsigned int lba, unsigned int count, const void *buf);` |
| `inb` | function | [`headers/kernel.h:29`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L29) | `static inline unsigned char inb(unsigned short port)` |
| `insw` | function | [`headers/kernel.h:47`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L47) | `static inline void insw(unsigned short port, unsigned short *buf,                         unsigne...` |
| `inw` | function | [`headers/kernel.h:37`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L37) | `static inline unsigned short inw(unsigned short port)` |
| `k_exec_user` | function | [`headers/kernel.h:641`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L641) | `int k_exec_user(void *entry, int argc, char **argv);` |
| `k_register_process` | function | [`headers/kernel.h:633`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L633) | `void k_register_process(const char *name, void *proc_entry);` |
| `k_register_program` | function | [`headers/kernel.h:632`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L632) | `void k_register_program(const char *name, prog_entry_t entry);` |
| `k_register_symbol` | function | [`headers/kernel.h:634`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L634) | `void k_register_symbol(const char *name, void *addr);` |
| `k_run_on_stack` | function | [`headers/kernel.h:646`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L646) | `int k_run_on_stack(void *stack_top, prog_entry_t entry, int argc, char **argv);` |
| `k_run_rel` | function | [`headers/kernel.h:642`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L642) | `int k_run_rel(prog_entry_t entry, int argc, char **argv);` |
| `k_spawn` | function | [`headers/kernel.h:631`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L631) | `int k_spawn(const char *name, int argc, char **argv);` |
| `k_user_fault_return` | function | [`headers/kernel.h:932`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L932) | `void k_user_fault_return(void);` |
| `kallocator_init` | function | [`headers/kernel.h:218`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L218) | `void kallocator_init(void);` |
| `katol` | function | [`headers/kernel.h:541`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L541) | `long katol(const char *s);` |
| `kbd_available` | function | [`headers/kernel.h:174`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L174) | `int kbd_available(void);` |
| `kbd_read` | function | [`headers/kernel.h:173`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L173) | `int kbd_read(void);` |
| `kbd_reset_for_shell` | function | [`headers/kernel.h:175`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L175) | `void kbd_reset_for_shell(void);` |
| `kcalloc` | function | [`headers/kernel.h:216`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L216) | `void *kcalloc(unsigned long nmemb, unsigned long size);` |
| `kernel_end` | variable | [`headers/kernel.h:878`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L878) | `extern unsigned long kernel_end;` |
| `kerrno` | variable | [`headers/kernel.h:505`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L505) | `extern int kerrno;` |
| `kevent_create` | function | [`headers/kernel.h:866`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L866) | `KFILE *kevent_create(unsigned long long initval, int semaphore);` |
| `kevent_read` | function | [`headers/kernel.h:867`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L867) | `long kevent_read(KFILE *f, unsigned long long *out);` |
| `kevent_readable` | function | [`headers/kernel.h:869`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L869) | `int kevent_readable(KFILE *f);` |
| `kevent_writable` | function | [`headers/kernel.h:870`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L870) | `int kevent_writable(KFILE *f);` |
| `kevent_write` | function | [`headers/kernel.h:868`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L868) | `long kevent_write(KFILE *f, unsigned long long v);` |
| `kexit` | function | [`headers/kernel.h:643`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L643) | `void kexit(int code);` |
| `kfclose` | function | [`headers/kernel.h:484`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L484) | `int kfclose(KFILE *f);` |
| `kfd_get` | function | [`headers/kernel.h:849`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L849) | `KFILE *kfd_get(int fd);` |
| `kfd_override` | function | [`headers/kernel.h:851`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L851) | `KFILE *kfd_override(int fd, KFILE *f);` |
| `kfd_poll_revents` | function | [`headers/kernel.h:860`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L860) | `int kfd_poll_revents(int fd);` |
| `kfd_put` | function | [`headers/kernel.h:850`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L850) | `void kfd_put(KFILE *f);` |
| `kfd_view` | struct | [`headers/kernel.h:839`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L839) | `` |
| `kfflush` | function | [`headers/kernel.h:518`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L518) | `int kfflush(KFILE *f);` |
| `kfgetc` | function | [`headers/kernel.h:509`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L509) | `int kfgetc(KFILE *f);` |
| `kfgets` | function | [`headers/kernel.h:510`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L510) | `char *kfgets(char *buf, int size, KFILE *f);` |
| `kfile_stderr` | function | [`headers/kernel.h:526`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L526) | `KFILE *kfile_stderr(void);` |
| `kfile_stdin` | function | [`headers/kernel.h:524`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L524) | `KFILE *kfile_stdin(void);` |
| `kfile_stdout` | function | [`headers/kernel.h:525`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L525) | `KFILE *kfile_stdout(void);` |
| `kfopen` | function | [`headers/kernel.h:483`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L483) | `KFILE *kfopen(const char *path, const char *mode);` |
| `kfprintf` | function | [`headers/kernel.h:545`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L545) | `int kfprintf(KFILE *f, const char *fmt, ...);` |
| `kfputc` | function | [`headers/kernel.h:517`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L517) | `int kfputc(int c, KFILE *f);` |
| `kfputs` | function | [`headers/kernel.h:516`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L516) | `int kfputs(const char *s, KFILE *f);` |
| `kfread` | function | [`headers/kernel.h:512`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L512) | `unsigned long kfread(void *ptr, unsigned long size, unsigned long nmemb, KFILE *f);` |
| `kfree` | function | [`headers/kernel.h:215`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L215) | `void kfree(void *ptr);` |
| `kfree_aligned` | function | [`headers/kernel.h:222`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L222) | `void kfree_aligned(void *ptr);` |
| `kfseek` | function | [`headers/kernel.h:514`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L514) | `int kfseek(KFILE *f, long offset, int whence);` |
| `kftell` | function | [`headers/kernel.h:515`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L515) | `long kftell(KFILE *f);` |
| `kfungetc` | function | [`headers/kernel.h:511`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L511) | `int kfungetc(int c, KFILE *f);` |
| `kfwrite` | function | [`headers/kernel.h:513`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L513) | `unsigned long kfwrite(const void *ptr, unsigned long size, unsigned long nmemb, KFILE *f);` |
| `kheap_size` | variable | [`headers/kernel.h:229`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L229) | `extern unsigned long kheap_size;` |
| `kjmpbuf` | struct | [`headers/kernel.h:650`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L650) | `` |
| `klog` | function | [`headers/kernel.h:562`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L562) | `void klog(log_level_t level, log_subsystem_t subsys, const char *fmt, ...);` |
| `klog_disable` | function | [`headers/kernel.h:568`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L568) | `void klog_disable(void);` |
| `klog_enable` | function | [`headers/kernel.h:569`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L569) | `void klog_enable(void);` |
| `klog_hexdump` | function | [`headers/kernel.h:564`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L564) | `void klog_hexdump(log_level_t level, log_subsystem_t subsys, const void *data, unsigned long len, const char *label);` |
| `klog_set_level` | function | [`headers/kernel.h:566`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L566) | `void klog_set_level(log_level_t level);` |
| `klog_set_subsys_level` | function | [`headers/kernel.h:567`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L567) | `void klog_set_subsys_level(log_subsystem_t subsys, log_level_t level);` |
| `klongjmp` | function | [`headers/kernel.h:652`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L652) | `void klongjmp(void *buf, int val) __attribute__((noreturn));` |
| `kmalloc` | function | [`headers/kernel.h:213`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L213) | `void *kmalloc(unsigned long size);` |
| `kmalloc_aligned` | function | [`headers/kernel.h:219`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L219) | `void *kmalloc_aligned(unsigned long size, unsigned long align);` |
| `kmalloc_fail_after` | variable | [`headers/kernel.h:214`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L214) | `extern long kmalloc_fail_after;` |
| `kmalloc_page` | function | [`headers/kernel.h:221`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L221) | `void *kmalloc_page(void);` |
| `kmemcmp` | function | [`headers/kernel.h:539`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L539) | `int kmemcmp(const void *a, const void *b, unsigned long n);` |
| `kmemcpy` | function | [`headers/kernel.h:537`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L537) | `void *kmemcpy(void *dst, const void *src, unsigned long n);` |
| `kmemmove` | function | [`headers/kernel.h:540`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L540) | `void *kmemmove(void *dst, const void *src, unsigned long n);` |
| `kmemset` | function | [`headers/kernel.h:538`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L538) | `void *kmemset(void *dst, int c, unsigned long n);` |
| `kmm_make_uncached` | function | [`headers/kernel.h:803`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L803) | `int kmm_make_uncached(unsigned long phys, unsigned long len);` |
| `kpipe_empty_wopen` | function | [`headers/kernel.h:853`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L853) | `int kpipe_empty_wopen(KFILE *f);` |
| `kpipe_is_write_end` | function | [`headers/kernel.h:854`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L854) | `int kpipe_is_write_end(KFILE *f);` |
| `kpipe_pair` | function | [`headers/kernel.h:852`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/headers/kernel.h#L852) | `int kpipe_pair(KFILE **rend_out, KFILE **wend_out);` |

Next: [SYMBOLS_p5.md](Agent-SYMBOLS_p5)
