# LSIS-AFS CLI Interface Contract

All implementations participating in interoperability testing must expose a command-line interface conforming to this specification. The language and internal architecture are free — only the external interface matters.

---

## Overview

Your implementation must provide a single entry point (executable, script, or wrapper) that accepts the commands below. The entry point can be anything:

- C/C++: `./lsis-afs`
- Java: `java -jar lsis-afs.jar`
- Python: `python -m lsis_afs`
- Rust: `./lsis-afs`
- Go: `./lsis-afs`
- Docker: `docker run --rm -v $(pwd):/data my-team`

For interop testing, we only care that the commands produce the correct outputs in the agreed formats.

---

## Commands

### generate-codes

Generate Gold codes for all 210 PRNs in hexadecimal format.

```
<entry> generate-codes [--output <file>]
```

| Option | Default | Description |
|--------|---------|-------------|
| `--output` | stdout | Output file path (or print to stdout) |

**Output format**: ASCII text, one line per PRN, 512 hex characters per line (2046 chips, MSB first, last 2 bits padded with zeros). No headers, no blank lines, no PRN labels.

**Example output** (first 3 lines):
```
5D6430...CF00CE
4C2FFF...CFD228
6CAF44...5F87BE
```

**Exit code**: 0 on success, non-zero on error.

---

### encode

Encode navigation data into a frame or I/Q signal.

```
<entry> encode --prn <N> --fid <F> --toi <T> --wn <W> --itow <I> --format <fmt> --output <file> [--rate <R>]
```

| Option | Required | Default | Description |
|--------|----------|---------|-------------|
| `--prn` | Yes | — | PRN number (1-210) |
| `--fid` | Yes | — | Frame ID (0-3) |
| `--toi` | Yes | — | Time of Interval (0-99) |
| `--wn` | Yes | — | Week Number (0-8191) |
| `--itow` | Yes | — | Interval Time of Week (0-503) |
| `--format` | Yes | — | Output format: `frame` or `iq32` |
| `--output` | Yes | — | Output file path |
| `--rate` | No | 1023000 | Sample rate in Hz (for iq32 only) |
| `--ced` | No | all zeros | Path to CED data file (128 bytes) |

**Output formats**:

`frame`: Raw binary file, exactly 6000 bytes. One byte per symbol (0x00 or 0x01). Structure: SP(68) || SB1(52) || Interleaved(5880).

`iq32`: Float32 little-endian interleaved I/Q. No header. File size = samples × 2 × 4 bytes. At default rate: 12 × 1,023,000 × 8 = 98,208,000 bytes (~94 MB).

**Exit code**: 0 on success, non-zero on error. Errors print to stderr.

---

### decode

Decode a frame or I/Q signal back to navigation data.

```
<entry> decode --prn <N> --format <fmt> --input <file> [--rate <R>]
```

| Option | Required | Default | Description |
|--------|----------|---------|-------------|
| `--prn` | Yes | — | PRN number (1-210) |
| `--format` | Yes | — | Input format: `frame` or `iq32` |
| `--input` | Yes | — | Input file path |
| `--rate` | No | 1023000 | Sample rate in Hz (for iq32 only) |

**Output**: Key-value pairs printed to stdout, one per line:

```
FID=0
TOI=42
WN=100
ITOW=250
CRC_SB2=PASS
CRC_SB3=PASS
CRC_SB4=PASS
```

| Key | Description |
|-----|-------------|
| `FID` | Decoded Frame ID (0-3) |
| `TOI` | Decoded Time of Interval (0-99) |
| `WN` | Decoded Week Number (0-8191) |
| `ITOW` | Decoded Interval Time of Week (0-503) |
| `CRC_SB2` | CRC check result: PASS or FAIL |
| `CRC_SB3` | CRC check result: PASS or FAIL |
| `CRC_SB4` | CRC check result: PASS or FAIL |

**Exit code**: 0 on success (all CRCs pass), 1 on decode failure, 2 on file error.

---

### validate-codes

Compare your codes against the reference (optional — only needed if running the reference container).

```
<entry> validate-codes <file>
```

This is provided by the reference Docker container. Teams do not need to implement this.

---

## File Format Specifications

### Gold Codes Text File (.txt)

```
Encoding:    ASCII
Lines:       210 (PRN 1 on line 1)
Line length: 512 hex characters (covers 2048 bits; only first 2046 are meaningful)
Characters:  0-9, A-F (uppercase) or 0-9, a-f (lowercase)
Line ending: LF (\n)
No header, no trailing blank line
```

The 2046 chips are packed MSB-first into hex nibbles. Since 2046 is not divisible by 4, the last nibble's 2 least-significant bits are zero-padded.

### Encoded Frame Binary (.frame)

```
Size:        Exactly 6000 bytes
Byte values: 0x00 (logic 0) or 0x01 (logic 1)
No header
Structure:   bytes[0..67]   = Sync pattern (68 symbols)
             bytes[68..119] = Subframe 1 BCH-encoded (52 symbols)
             bytes[120..5999] = Interleaved SB2+SB3+SB4 (5880 symbols)
```

### I/Q Signal Binary (.iq32)

```
Sample format: IEEE 754 float32 (4 bytes per component)
Byte order:    Little-endian
Layout:        I₁ Q₁ I₂ Q₂ ... (interleaved)
No header
File size:     num_samples × 8 bytes
Default:       12 seconds × 1,023,000 samples/s × 8 = 98,208,000 bytes
```

### Decoded Output (stdout)

```
Format:      KEY=VALUE, one per line
Line ending: LF (\n)
Keys:        FID, TOI, WN, ITOW, CRC_SB2, CRC_SB3, CRC_SB4
No extra whitespace, no quotes around values
```

---

## Docker Container Interface (Recommended)

Teams are strongly encouraged to provide a Docker image with this interface:

```dockerfile
# Dockerfile
FROM <base>
# ... build steps ...
ENTRYPOINT ["your-entry-point"]
```

The container must accept the same commands:

```bash
docker run --rm -v /shared:/data <team-image> generate-codes --output /data/codes.txt
docker run --rm -v /shared:/data <team-image> encode --prn 1 --fid 0 --toi 42 --wn 100 --itow 250 --format iq32 --output /data/signal.iq32
docker run --rm -v /shared:/data <team-image> decode --prn 1 --format iq32 --input /data/signal.iq32
```

### Container requirements:
- Working directory: `/data` (where volume-mounted files are accessible)
- No network access needed
- Maximum memory: 512 MB
- Maximum execution time: 60 seconds per command (except signal generation: 300 seconds)

---

## Standard Test Cases

The following test cases will be used during interoperability testing. Teams should validate against these before the workshop.

### Test Case 1: Baseline

```
PRN=1, FID=0, TOI=0, WN=0, ITOW=0, CED=all_zeros
```

### Test Case 2: Standard

```
PRN=1, FID=0, TOI=42, WN=100, ITOW=250, CED=all_zeros
```

### Test Case 3: Boundary (max values)

```
PRN=12, FID=3, TOI=99, WN=8191, ITOW=503, CED=all_zeros
```

### Test Case 4: Non-trivial CED

```
PRN=5, FID=2, TOI=50, WN=1000, ITOW=100, CED=alternating_0x55_0xAA
```

### Test Case 5: All interim PRNs

```
PRN=1..12, FID=0, TOI=42, WN=100, ITOW=250, CED=all_zeros
```

---

## Compliance Checklist

Before the workshop, verify your implementation passes these checks:

- [ ] `generate-codes` produces exactly 210 lines
- [ ] Each line is exactly 512 hex characters
- [ ] `encode --format frame` produces exactly 6000 bytes
- [ ] First 68 bytes of frame match sync pattern (0xCC63F74536F49E04A...)
- [ ] `encode --format iq32` at rate 1023000 produces 98,208,000 bytes
- [ ] `decode` of your own encoded output recovers the original parameters
- [ ] `decode` of the reference container's output recovers correct parameters
- [ ] Exit codes are correct (0 for success)
- [ ] Output goes to stdout (not stderr) for decoded values
- [ ] No extraneous output on stdout (info/progress goes to stderr)
