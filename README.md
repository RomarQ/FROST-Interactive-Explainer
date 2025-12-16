# FROST Interactive Explainer

An interactive visualization of [RFC 9591: FROST (Flexible Round-Optimized Schnorr Threshold Signatures)](https://datatracker.ietf.org/doc/rfc9591/).

## Overview

This single-page application explains how FROST threshold signatures work through:

- **Visual representations** of signers and the coordinator
- **Step-by-step walkthrough** of the two-round signing protocol
- **Interactive demo** with animated message flows
- **Technical details** including formulas and ciphersuites

## Features

- **Overview**: Introduction to threshold signatures and configurable t-of-n threshold
- **Participants**: Roles of signers and the coordinator
- **Round 1**: Nonce generation and commitment phase
- **Round 2**: Signature share computation
- **Aggregation**: Combining shares into a final Schnorr signature
- **Interactive Demo**: Animated visualization of the complete protocol
- **Ciphersuites**: All five RFC 9591 ciphersuites explained

## References

- [RFC 9591: FROST](https://datatracker.ietf.org/doc/rfc9591/)
- [FROST Paper (Komlo & Goldberg)](https://eprint.iacr.org/2020/852)