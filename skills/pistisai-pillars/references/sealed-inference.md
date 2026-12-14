# Sealed profiles — egress, escalation, hardware

Depth for the Aigent pillar's *Sealed profiles* rule. Use when deciding whether a machine can host
a sealed profile, or whether a cloud path is legal for one.

## Sealing governs egress, not connectivity

- **Inbound product traffic is allowed** — installer, model files, signed updates, package fetches.
- **Outbound user data is forbidden** — documents, mail, conversations, embeddings, telemetry, crash
  dumps.
- **The user's own third-party files stay reachable** (their Drive, their mail server): that is
  existing access, not an export.

So the proof is a network **egress audit** — network up, every connection captured, no user content
leaving — plus a disconnected run. Updates must be signature-verified.

## The wall

Local inference not possible means the profile **blocks**. It does not warn-and-proceed, and it never
falls back to cloud. "This machine cannot run the model you need" is the honest answer.

## Escalation for larger intelligence

Industry-approved, DPA-backed providers only, through the existing Cloud services consent switch:
never an open internet model, never a silent fallback when the local model is weak, and never a
per-provider consent flow. Personal setups may use cloud inference with consent.

**Cloud inference is legal in a sealed profile only when all four hold:**

1. **Customer explicit approval** — recorded, attributable, revocable; not a checkbox buried in a
   wizard.
2. **Field legality** — the customer's own professional rules allow it. Notary, lawyer and medical
   secrecy is theirs to determine, not ours to assume.
3. **Provider documented** — processing location, retention policy, and a signed data-processing
   agreement.
4. **Scope defined** — the approval names what may leave (a task, a document class, a question),
   never "the agent may use the internet".

## Hardware floor

The machine must load a decent local model: **70B at 4-bit (Q4_K_M) needs roughly 42.8 GB of weights
alone**, before any context. Realistic sealed floors:

- Mac Studio, 96 GB+ unified memory (M5 Ultra or later) — the preferred complete sealed station.
- Apple Silicon at 128 GB+ unified memory.
- AMD Ryzen AI Max+ 395 (Strix Halo) at 128 GB LPDDR5X — the non-Apple large-memory option (e.g.
  GMKtec EVO-X2).
- NVIDIA RTX 5090 at 32 GB VRAM — the discrete card floor.
- NVIDIA DGX Spark (128 GB) — the standing reference for local AI. Measure every local-performance
  claim against it whether or not a customer buys one.

**Beelink GTi15** is a cheap entry point and expensive once configured up: the floor, never the
recommendation. **Spill-only local** (weights spilling from VRAM into system RAM) keeps inference on
the machine — slower, not exposed, acceptable.

**Never suggest a Mac mini** for a sealed host: its memory ceiling cannot load a 70B model at 4-bit.

**A cloud-hosted local LLM** — a model on a private server reached by API — is cloud for a sealed
profile: the data path leaves the machine. It is not an escape hatch.

## Hardware research

1. Tier by capacity: group options by memory and compute tier.
2. Price with the source, read at query time — the vendor's own newsroom, retailer listings, national
   electronics retailers. Never quote a hardware price as stable; this market has moved by most of
   the price inside one release cycle.
3. Compare unified-memory boxes against discrete-GPU mini-PCs, and say which trade the customer is
   actually making.
4. Invent no number. A price you did not read today is a claim, not a quote.
