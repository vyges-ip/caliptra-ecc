# Caliptra ECC

ECDSA/ECDH P-384 accelerator from the [CHIPS Alliance Caliptra Root of Trust](https://github.com/chipsalliance/caliptra-rtl).

## Features

- **Curve**: NIST P-384 (secp384r1)
- **Operations**: Key generation, ECDSA signing (RFC 6979), ECDSA verification, ECDH shared key, public key validation
- **Bus**: AHB-Lite slave (32-bit)
- **Arithmetic**: Radix-48 pipelined Montgomery multiplier with processing element array
- **Key management**: KeyVault read (2 ports) and write (1 port), PCR signing data input
- **Side-channel countermeasures**:
  - Point randomization (projective coordinates, Coron CHES 1999)
  - Scalar blinding (192-bit random, k' = k + r*order)
  - Signature masking (split computation with random d)
  - HMAC-DRBG for deterministic nonce (RFC 6979)

## Architecture

```
ecc_top (AHB-Lite slave wrapper)
├── ahb_slv_sif (AHB adapter)
├── ecc_reg (register file, 2110 lines)
└── ecc_dsa_ctrl (DSA controller)
    ├── ecc_dsa_sequencer (operation sequencing)
    ├── ecc_arith_unit (point multiplication + field arithmetic)
    │   ├── ecc_pm_ctrl (point multiplication controller)
    │   ├── ecc_pm_sequencer (micro-op sequencing)
    │   ├── ecc_fau (field arithmetic unit)
    │   ├── ecc_montgomerymultiplier (Radix-48, 384-bit)
    │   │   ├── ecc_pe_first / ecc_pe / ecc_pe_final
    │   │   └── ecc_mult_dsp (FPGA DSP support)
    │   └── ecc_ram_tdp_file (true dual-port RAM)
    ├── ecc_scalar_blinding (SCA countermeasure)
    └── ecc_hmac_drbg_interface (RFC 6979 DRBG)
```

## Supported Operations

| Command | Code | Description |
|---------|------|-------------|
| keygen | 0x1 | Elliptic curve key pair generation |
| sign | 0x2 | ECDSA signing with deterministic nonce (RFC 6979) |
| verify | 0x4-0x6 | ECDSA signature verification (3 phases) |
| pk_chk | 0x7 | Public key validation |
| shared_key | 0x8 | ECDH shared key computation |

## Upstream

Extracted from [chipsalliance/caliptra-rtl](https://github.com/chipsalliance/caliptra-rtl) `src/ecc`. See `upstream.yaml` for commit tracking.

## License

Apache-2.0 — see [LICENSE](LICENSE).
