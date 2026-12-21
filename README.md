# `rattle-snappy`

Google **Snappy** raw LZ77 block compressor/decompressor and **Snappy Framing Format** (`\xff\x06\x00\x00sNaPpY` stream + masked Castagnoli `CRC-32C` 64 KiB chunks) written in 100% pure Rattle with zero external dependencies.

## Features

- **Snappy Raw Block Format**: LEB128 uncompressed length prefix, 1/2/3/4-byte extended literals, and 1-byte/2-byte/4-byte LZ77 back-reference copy tags with strict decompression bomb bounds.
- **Snappy Framing Format (`x-snappy-framed` / `.sz`)**: Stream identifier verification, 65,536-byte chunking, incompressible raw-chunk fallback (`0x01`), skippable chunks (`0x80..=0xFE`), and masked Castagnoli `CRC-32C` (`((crc >> 15) | (crc << 17)) + 0xa282ead8`).

## License

Apache-2.0
