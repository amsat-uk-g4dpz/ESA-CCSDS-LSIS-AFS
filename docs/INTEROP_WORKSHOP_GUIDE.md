# LSIS-AFS Interoperability Workshop Guide

This document provides a practical framework for running an interoperability workshop where teams with different implementations test their code together.

---

## Principles

- **File exchange is the common ground.** Teams use different languages, OSes, and build systems. They cannot call each other's APIs. Instead, they produce and consume standardized intermediate files.
- **Start simple, build up.** Each level validates a prerequisite for the next. Don't attempt signal-level interop if code generation doesn't match.
- **Binary comparison where possible.** Either the outputs are byte-identical or they aren't. No subjective judgements at the lower levels.

---

## What Teams Should Prepare Before the Workshop

Each team should arrive with a Docker container (strongly recommended) or standalone CLI tools conforming to the interface contract in `docs/CLI_CONTRACT.md`.

### Required CLI Commands

Your implementation must support these commands (regardless of language):

```bash
<your-entry> generate-codes --output codes.txt
<your-entry> encode --prn 1 --fid 0 --toi 42 --wn 100 --itow 250 --format frame --output frame.bin
<your-entry> encode --prn 1 --fid 0 --toi 42 --wn 100 --itow 250 --format iq32 --rate 1023000 --output signal.iq32
<your-entry> decode --prn 1 --format iq32 --rate 1023000 --input signal.iq32
```

The entry point can be anything appropriate to your language:
- `./lsis-afs` (compiled binary)
- `python -m lsis_afs` (Python)
- `java -jar lsis-afs.jar` (Java)
- `docker run --rm -v $(pwd):/data my-team` (Docker)

See `docs/CLI_CONTRACT.md` for the full specification including file formats and expected output.

### Docker Container (Strongly Recommended)

Package your implementation as a Docker image. This eliminates dependency issues during the workshop and enables automated N×N interop testing using the harness script (`docker/interop_harness.sh`).

### Pre-Workshop Validation

Before arriving, verify your implementation against the reference container:

```bash
# Validate your codes
docker run -v $(pwd):/data lsis-afs validate-codes /data/my_codes.txt

# Validate your frame
docker run -v $(pwd):/data lsis-afs validate-frame /data/my_frame.frame \
    --prn 1 --fid 0 --toi 42 --wn 100 --itow 250

# Decode a reference signal with your implementation
docker run -v $(pwd):/data lsis-afs encode \
    --prn 1 --fid 0 --toi 42 --wn 100 --itow 250 \
    --format iq32 --output /data/ref_signal.iq32
<your-entry> decode --prn 1 --format iq32 --input ref_signal.iq32
```

---

## Agreed File Formats

### Spreading Codes (.txt)

```
Format: ASCII text, one line per PRN
Content: Hexadecimal representation of the code, MSB first
Lines:   210 (PRN 1 on line 1, PRN 210 on line 210)
Example: 5D6430...CF00CE (full 2046-chip code as hex, 512 hex chars per line)
```

### Encoded Frame (.frame)

```
Format: Raw binary, no header
Content: One byte per symbol (0x00 or 0x01)
Length:  Exactly 6000 bytes
Order:   SP(68) || SB1(52) || Interleaved SB2+SB3+SB4 (5880)
```

### I/Q Signal (.iq32)

```
Format:      Binary, no header
Sample type: Float32, little-endian
Layout:      Interleaved I, Q, I, Q, ...
Sample rate: 1.023 MHz (default) or as agreed
Duration:    12 seconds
File size:   ~94 MB at 1.023 MHz (12 × 1,023,000 × 2 × 4 bytes)
```

### Recovered Data (stdout)

```
Format: Key-value text, one field per line
Example:
  PRN=1
  FID=0
  TOI=42
  WN=100
  ITOW=250
  CRC_VALID=true
```

---

## Workshop Levels

### Level 0: Spreading Code Validation (30 minutes)

**Goal**: Verify that all teams generate identical spreading codes.

**Procedure**:
1. Each team generates Gold codes for PRN 1-210 and exports to text file
2. Teams exchange files (USB drive or shared folder)
3. Diff the files: `diff team_a_codes.txt team_b_codes.txt`

**Pass criteria**: Byte-identical output from all teams.

**If codes don't match**:
- Compare first 24 chips (hex) against Appendix C tables
- Check PRN 1 first: expected first 24 chips = `5D6430`
- Likely causes: wrong polynomial, wrong shift direction, wrong init vector interpretation

**Time estimate**: 5 minutes to generate, 25 minutes to compare and debug mismatches.

---

### Level 1: Encoded Frame Validation (45 minutes)

**Goal**: Verify that all teams produce identical encoded frames from the same input.

**Agreed test input**:
```
PRN  = 1
FID  = 0
TOI  = 42
WN   = 100
ITOW = 250
CED  = all zeros (128 bytes)
Health = 0x00
Time_conv = all zeros (32 bytes)
Spare = alternating 0/1 starting with 0
```

**Procedure**:
1. Each team encodes the agreed input into a 6000-byte frame file
2. Exchange files
3. Binary compare: `cmp -l team_a.frame team_b.frame | head -20`

**Pass criteria**: Byte-identical 6000-byte frame files.

**If frames don't match**:

Export intermediate products to narrow down the divergence:

| File | Content | Size |
|------|---------|------|
| sb1_encoded.bin | BCH-encoded SB1 (52 symbols) | 52 bytes |
| sb2_pre_ldpc.bin | SB2 data + CRC before LDPC | 150 bytes |
| sb2_encoded.bin | LDPC-encoded SB2 | 2400 bytes |
| sb3_encoded.bin | LDPC-encoded SB3 | 1740 bytes |
| sb4_encoded.bin | LDPC-encoded SB4 | 1740 bytes |
| pre_interleave.bin | Concatenated SB2+SB3+SB4 before interleaving | 5880 bytes |
| post_interleave.bin | After interleaving | 5880 bytes |

Compare these pairwise to find the first component that diverges.

---

### Level 2: Signal File Exchange (45 minutes)

**Goal**: Verify that one team's encoder produces signals that another team's decoder can process.

**Procedure**:
1. Each team generates an I/Q signal from the Level 1 frame (PRN 1, 1.023 MHz sample rate)
2. Exchange signal files
3. Each team attempts to decode the other team's signal file
4. Compare recovered data against the agreed test input

**Pass criteria**: Recovered PRN, FID, TOI, WN, ITOW match the original encoded values.

**Notes**:
- Signal files are large (~94 MB). Use USB drives or fast local network.
- If a team doesn't have a decoder yet, they can still generate signals for others to decode.
- Float32 precision differences may cause tiny sample-level variations. The decoder should handle this — it's not a bit-exact comparison at the signal level.

---

### Level 3: Cross-Decode (60 minutes)

**Goal**: Full interoperability — Team A encodes, Team B decodes, and vice versa.

**Procedure**:
1. Pair up teams (A↔B, C↔D, etc.)
2. Team A chooses navigation data, encodes it, generates I/Q signal, hands file to Team B
3. Team B decodes the signal, reports recovered data back to Team A
4. Team A verifies the recovered data matches what was encoded
5. Swap roles and repeat
6. Rotate pairs if time allows

**Suggested test cases** (use all 12 interim PRNs):

| Test | PRN | FID | TOI | WN | ITOW |
|------|-----|-----|-----|-----|------|
| 1 | 1 | 0 | 0 | 0 | 0 |
| 2 | 1 | 0 | 42 | 100 | 250 |
| 3 | 5 | 2 | 99 | 8191 | 503 |
| 4 | 12 | 3 | 50 | 1000 | 100 |

**Pass criteria**: All navigation data fields recovered correctly for all test cases.

---

## Workshop Agenda (Example: 3.5 hours)

| Time | Activity | Duration |
|------|----------|----------|
| 09:00 | Introduction, format overview, team pairing | 15 min |
| 09:15 | Level 0: Code generation comparison | 30 min |
| 09:45 | Level 1: Frame encoding comparison | 45 min |
| 10:30 | Break | 15 min |
| 10:45 | Level 2: Signal file exchange | 45 min |
| 11:30 | Level 3: Cross-decode pairs | 60 min |
| 12:30 | Results summary, discussion, wrap-up | 15 min |

---

## For Workshop Organizers

### Preparation Checklist

- [ ] Publish this guide and file format specs to all teams at least 2 weeks before the workshop
- [ ] Confirm all teams have at least one CLI tool ready (even if only code generation)
- [ ] Prepare USB drives or set up a shared network folder
- [ ] Have the C reference implementation outputs pre-generated for all test cases
- [ ] Print the agreed test input values on a poster/whiteboard
- [ ] Prepare a simple validation script (see below)

### Reference Outputs

Generate reference outputs from the C implementation before the workshop:

```bash
# In the lsis-afs/build directory:
./examples/generate_gold_codes --format hex --output gold_codes_reference.txt
./examples/example_encode --prn 1 --fid 0 --toi 42 --wn 100 --itow 250 --output frame_reference.frame
./examples/example_signal --input frame_reference.frame --prn 1 --rate 1023000 --output signal_reference.iq32
```

### Validation Script

A minimal comparison helper:

```bash
#!/bin/bash
# compare_outputs.sh <reference_file> <team_file>
if cmp -s "$1" "$2"; then
    echo "PASS: Files are identical"
else
    FIRST_DIFF=$(cmp -l "$1" "$2" 2>/dev/null | head -1)
    echo "FAIL: First difference at byte ${FIRST_DIFF}"
    echo "Reference size: $(wc -c < "$1") bytes"
    echo "Team size:      $(wc -c < "$2") bytes"
fi
```

### Handling Disputes

If two teams produce different outputs and can't resolve who is correct:
1. Compare both against the C reference implementation output
2. Check against Annex3 reference codes (for Level 0)
3. The specification is the final authority — if the reference implementation has a bug, the spec wins

### Partial Participation

Not all teams will have all components ready. This is fine:

| Team has... | Can participate in... |
|-------------|----------------------|
| Code generation only | Level 0 |
| Encoder only (no decoder) | Levels 0, 1, 2 (generate for others) |
| Decoder only (no encoder) | Levels 2, 3 (decode others' signals) |
| Full pipeline | All levels |

Even Level 0 participation is valuable — it confirms the foundational algorithm is correct.

---

## Troubleshooting Common Issues

### "Our codes match Annex3 but not the other team's"
- One team likely has correct codes, the other doesn't. Compare both against Annex3.

### "Frames are almost identical but differ at byte X"
- Export intermediate products. The divergence narrows to one component (BCH, LDPC, CRC, or interleaver).

### "Signal decoding fails completely — no sync detected"
- Check endianness of the I/Q file (little-endian float32 is the agreed format)
- Check sample rate matches (1.023 MHz)
- Verify BPSK mapping convention (logic 0 → +1.0, logic 1 → -1.0)

### "Signal decodes but data is wrong"
- Frame sync found the wrong boundary — check sync pattern polarity
- Interleaver/deinterleaver mismatch — compare pre/post interleave files
- CRC passes but data wrong — likely a bit-ordering issue in subframe parsing

### "File sizes don't match"
- Frame file must be exactly 6000 bytes (one byte per symbol, not bit-packed)
- Signal file size = sample_rate × duration × 2 (I+Q) × 4 (float32) bytes

---

## After the Workshop

Teams should document their interop results in their final submission:
- Which teams they tested with
- Which levels passed
- Any issues encountered and how they were resolved
- Files exchanged (include as evidence if possible)

Successful interoperability testing demonstrates implementation correctness more convincingly than unit tests alone — it proves two independent implementations of the same specification produce compatible results.


---

## Automated N×N Interop Testing

When all teams provide Docker containers conforming to the CLI contract, full pairwise interoperability testing can be automated using the harness script:

```bash
# Register team containers (one Docker image name per line)
cat > teams.txt <<EOF
lsis-afs
team-alpha
team-bravo
team-charlie
EOF

# Run full interop matrix
./docker/interop_harness.sh
```

The harness will:
1. Have each team generate Gold codes and compare against the reference
2. Have each team encode a standard test frame and compare
3. Have each team generate an I/Q signal
4. Cross-decode: every team's encoder output is decoded by every other team's decoder
5. Print a pass/fail matrix and summary

### Example Output

```
━━━ Level 3: Cross-Decode (Encoder → Decoder) ━━━

Encoder↓ Dec→  lsis-afs      team-alpha    team-bravo    team-charlie
─────────────  ─────────────  ─────────────  ─────────────  ─────────────
lsis-afs       ✓ PASS        ✓ PASS        ✓ PASS        ✓ PASS
team-alpha     ✓ PASS        ✓ PASS        ✓ PASS        ✗ FAIL
team-bravo     ✓ PASS        ✓ PASS        ✓ PASS        ✓ PASS
team-charlie   ✗ FAIL        ✗ FAIL        ✗ FAIL        ✓ PASS
```

This immediately shows that team-charlie's encoder has an issue (others can't decode its output) while its decoder also has a separate issue (can't decode team-alpha's output).

### Running Specific Pairs

To test just two teams against each other:

```bash
./docker/interop_harness.sh team-alpha team-bravo
```

### Adding the Reference Implementation

The reference container (`lsis-afs`) should always be included as the first entry. It serves as the ground truth — if a team passes against the reference but fails against another team, the other team likely has the bug.
