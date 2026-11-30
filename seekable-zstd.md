# Compression and Seeking in CTFS

CTFS uses per-chunk Zstd compression with companion index streams to provide random access within compressed data. This document describes how compression and seeking work.

## Chunked Compressed Table

Records are grouped into chunks of configurable size (per-stream), each chunk independently compressed with Zstd. This is the standard compression model for all CTFS data streams.

### Chunk Format

Chunks contain **only compressed data** -- no inline headers. All metadata lives in the companion index.

```
foo.dat:  [compressed_chunk_0][compressed_chunk_1][compressed_chunk_2]...
```

Each chunk is independently decompressible (no cross-chunk dependencies). All chunks except the last contain exactly `chunk_size` records. The last chunk contains the remainder.

### Companion Index, Seeking and the Writer Protocol

For each chunked data stream `foo.dat`, a companion index `foo.idx`, a separate CTFS internal file,
gives the byte offset of every chunk, so a reader reaches record N by inflating one chunk. The index
format, O(1) seeking, the writer protocol, and how a reader bounds the last chunk of a stream that is
still being written are specified in [ctfs-container.md](ctfs-container.md) §7.

Different streams use different chunk sizes based on their record sizes -- `steps.dat` (2-4 byte records) benefits from larger chunks, `calls.dat` (100+ byte records) from smaller ones.

The index is written incrementally as chunks complete, so seeking is available during active recording with no finalization step.

## Network Access

When reading over a network, the companion index enables efficient chunk-level fetching:

1. Fetch the index (a single small CTFS file, typically one or two blocks)
2. Compute chunk number from record ID
3. Read the chunk's byte offset from the local index
4. Issue a single HTTP range request for the target chunk
5. Decompress locally

This avoids fetching the entire data stream.

## Configuration

Default Zstd compression level: 3.

Chunk sizes are configurable per stream. Smaller chunks give finer seek granularity but lower compression ratio. Larger chunks compress better but require decompressing more data per seek. Default: 4096 records per chunk.

A producer may use this format with a record size of **one byte**, so that
`chunk_size` counts bytes. The MCR recorder stores its memory-snapshot payloads
that way; how, and under which members, is specified in `codetracer-specs`
`spec/Trace-Files/CTFS-Binary-Format.md` §2.5 (moved there from
[internal-files.md](internal-files.md) on 2026-10-07).
