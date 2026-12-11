## Changelog

### Version 1.2.1
- libobmm: take `struct hisi_ummu_tdev_info` from the kernel UAPI header `<linux/hisi_ummu.h>` instead of a private copy (no ABI change); building libobmm now needs kernel headers that provide it (OLK-6.6 commit `f8291fecc3818`)

### Version 1.2.0
- Add libobmm-accel: multi-threaded NC-aware memory copy library (memcpy_nc_mt)

### Version 1.1.0
- Add online backend switch for obmm_shmdev devices: obmm_switch_begin_import, obmm_switch_begin_export, obmm_switch_end
- obmm_switch_end() is asynchronous: a 0 return only means the finisher is queued; callers must poll switch_state until IDLE (commit) or STRANDED (failure)
- Support import -> import and import -> export pool migration without destroying the device
- Add OBMM_MMAP_FLAG_SWITCH_OLD/SWITCH_NEW mapping in the switch gap
- Add switch_state, switch_flush_result, mmap_granu and mmap_mode sysfs attributes

### Version 1.0.1
- Add syslog logging for OBMM operations

### Version 1.0.0
- Initial release
- Core export/import APIs
- Ownership management
