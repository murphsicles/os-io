# os-io — Standard OS I/O and memory primitives for Zeta

**Namespace:** `@os/io`

Centralises all common `extern fn` OS declarations that Zeta programs need.
Single source of truth — no more ad-hoc extern fn declarations across packages.

## Provided functions

### Memory
- `malloc(size)` — heap allocation
- `free(ptr)` — heap deallocation
- `mmap_alloc(addr, len, prot, flags, fd, offset)` — memory mapping
- `munmap_free(addr, len)` — unmap memory

### File I/O
- `open(path, flags, mode)` — open file
- `close(fd)` — close file descriptor
- `read(fd, buf, count)` — read from fd
- `write(fd, buf, count)` — write to fd
- `pread(fd, buf, count, offset)` — positioned read
- `pwrite(fd, buf, count, offset)` — positioned write
- `fsync(fd)` — sync to disk

### Time
- `current_time_us()` — monotonic microsecond clock

## Usage

```zeta
use os::io::{malloc, free, read, write};
let buf: i64 = malloc(4096);
let bytes: i64 = read(0, buf, 4096);
write(1, buf, bytes);
free(buf);
```

## License

MIT — The Zeta Foundation
