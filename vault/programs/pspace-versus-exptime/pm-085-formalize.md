---
id: "pm-085-formalize"
type: step
program: "pspace-versus-exptime"
title: "Formalize PSPACE versus EXPTIME in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 3
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/pspace-versus-exptime/#step-pm-085-formalize"
tags:
  - agihome/step
  - agihome/program/pspace-versus-exptime
  - agihome/status/verified
---

# Formalize PSPACE versus EXPTIME in Lean 4

Program: [[programs/pspace-versus-exptime/index|PSPACE versus EXPTIME]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of PSPACE versus EXPTIME: Determine whether PSPACE=EXPTIME for languages over finite binary strings in the standard deterministic multitape Turing-machine model with a read-only input tape and work tapes. PSPACE is the union over integers k>=1 of DSPACE(n^k), with asymptotic constant factors allowed and read-only input cells not counted as work space. EXPTIME is the union over integers k>=1 of DTIME(2^(n^k)), with asymptotic constant factors allowed. Machines are total deciders that halt on every input. This is an unrelativized equality of the full classes, not of one fixed resource exponent.

## Dependencies

### Unlocks

- [[programs/pspace-versus-exptime/pm-085-frontier|Map barriers, subcases & attack frontier for PSPACE versus EXPTIME]]
- [[programs/pspace-versus-exptime/frt_237d24fc9276|Push the frontier: PSPACE versus EXPTIME]]

<!-- agihome:end -->

## Notes
