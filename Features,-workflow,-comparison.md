# rkcheck's features
|Feature|Engine|
|-|-|
|File parser, unpack, decompression| LibClamAV |
|File scan | LibClamAV, LibYara|
|Memory Scan| LibClamAV (fully support Clam's signatures), LibYara|
|Heuristic process check | LibYara |
|Rule syntax, False positives, False negatives| Yara's CI|

- Scan flags are set by default. There's no options for user to modify it (for now)
- By default, ClamAV's modules like parse PE, ELF are disabled. It will be enabled if ClamAV's signatures is being used.

# rkcheck scan workflow
## File scan
1. Access the file using ClamAV engine. ClamAV will parse / decompress file and give file descriptor
2. Scan file descriptor with Yara engine. If a rule matches, the scan result will be sightly faster than original ClamAV
3. If all rules didn't match, keeps scanning with ClamAV signatures (requires user to enable ClamAV signatures).

## Memory scan
1. Iterate all running processes in procfs (or given list of PID from user)
2. Use Yara's YR_MEMORY_BLOCK_ITERATOR to iterate over memory blocks
3. Calculate memory blocks belong to a same binary file
4. Scan the whole memory blocks that's mapped from a binary file, or scan single memory block (Heap, stack, ...)

# How about rootkit detection?
There are some rootkit types in Linux:
1. User-land rootkit, use LD Preload
2. Kernel-land rootkit, use Linux Kernel Module
3. Kernel-land rootkit, use eBPF

Current version of rkcheck has no mechanism to detect them. However, in theory it's possible to defeat the LD Preload stuff with static compile. Current LibClam version on Debian doesn't provide static library of ClamAV so it's impossible to build a version that can bypass LD Preload hook.

The kernel-land rootkit requires better mechanism to get fingerprints of modules. I would like to research more in the future.

# Comparison of Yara and ClamAV engine
| | ClamAV | Yara |
|---|---|---|
|Metadata collector|PE, ELF, Mach-O. However, the metadata info is really basic|PE, ELF, Mach-O, Dotnet, Java-class. ELF metadata is much better than ClamAV|
|File parser and decompression|Many file parsers, decompression|No|
|Unpacker|Some basic unpackers|No|
|Memory scan (Linux)|No|Yes|
|Emulator|No|No|
|Easy to write signatures|No|Yes|
|Strong file's metadata to signatures|No|Yes|
|Memory management when load big database|No|No|