# Persistent config data

All configuration parameters can be found at `/firmware/common/portapack_persistent_memory.cpp`

Configuration parameters are stored as uint32_t and int64_t variables inside **data_t Struct**.

The data_t struct persists inside a **backup_ram region** defined in `/firmware/common/memory_map.hpp`
