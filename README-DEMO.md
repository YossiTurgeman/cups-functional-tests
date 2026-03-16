# Amp Code Demo for HP Indigo — Functional Test Generation

## What Amp Generated

Three comprehensive functional test suites for the **CUPS** open-source printing system
(the industry-standard print system that HP Indigo presses interact with via IPP):

| Test File | Tests | Focus |
|-----------|-------|-------|
| `test-ipp-functional.c` | 45+ tests | IPP protocol: message lifecycle, attributes, media-col collections, multi-value finishings, operation/status string mapping, complete Indigo job simulation |
| `test-job-functional.c` | 40+ tests | Print job lifecycle: option management, job state machine (PENDING→HELD→PROCESSING→COMPLETED), Indigo-specific jobs (color brochure, duplex+staple, label printing) |
| `test-media-functional.c` | 50+ tests | Media handling: PWG size lookups, custom label/packaging sizes, PPD loading, option marking, page dimensions, media type constants |

## HP Indigo-Relevant Scenarios Covered

- **High-volume color brochure** — 5,000 copies, A3 coated stock, duplex, trim finishing
- **Label printing** — Custom 80x120mm wine labels, 10,000 copies, borderless, roll media
- **Duplex + staple booklet** — 1,000 copies, A4, two-sided, corner staple
- **Media-col collections** — Exact media specification with size, type, source, margins (how Indigo communicates with RIP)
- **Job state machine** — PENDING → HELD → PROCESSING → COMPLETED transitions
- **Custom media sizes** — Wine labels, food packaging, stickers, business cards, max Indigo sheet

## How to Compile (against CUPS source tree)

```bash
# From this directory (C:\AMP\CUPS), CUPS source is already cloned in cups-source/

# Build CUPS library (already done — libcups.so.2 and libcups.a in cups-source/cups/)
cd cups-source
CFLAGS="-I../local-include" CPPFLAGS="-I../local-include" LDFLAGS="-L../local-lib" \
  ./configure --with-components=libcups && make
cd ..

# Compile the test files
CFLAGS="-I./cups-source -I./local-include"
LDFLAGS="-L./cups-source/cups -L./local-lib -lcups -lavahi-client -lavahi-common -lz -lssl -lcrypto -lpthread -lm"
gcc $CFLAGS -o test-ipp-functional test-ipp-functional.c $LDFLAGS
gcc $CFLAGS -o test-job-functional test-job-functional.c $LDFLAGS
gcc $CFLAGS -o test-media-functional test-media-functional.c $LDFLAGS

# Run tests
export LD_LIBRARY_PATH="./cups-source/cups:./local-lib:$LD_LIBRARY_PATH"
./test-ipp-functional
./test-job-functional
./test-media-functional ./cups-source/cups/test.ppd
```

## Demo Talking Points

1. **Amp read and understood** the entire CUPS codebase — 1,474 files, C code, IPP protocol spec
2. **Amp followed existing conventions** — uses the project's own `test-internal.h` framework (`testBegin`/`testEnd`)
3. **Amp generated domain-specific tests** — not generic stubs, but real digital press scenarios (media-col, finishings, job states) that HP Indigo engineers recognize
4. **130+ functional tests** generated in minutes, covering protocol, job lifecycle, and media handling
5. **Zero manual coding** — Amp handled the includes, API usage, data construction, and assertions
