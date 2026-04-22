# ace-step-causal-experiments

Causal intervention experiments for ACE-Step 1.5's lyric encoder.

## Motivation

This repo tests whether the linearly decodable artist signal from the lyric encoder is **causally used** by the model to shape generated audio — or whether it's merely decodable but functionally inert.

## Approach

We use **nullspace projection** to remove the artist-identity subspace (derived via SVD on the probe's weight matrix) from the lyric encoder output at inference time. Generated audio is then compared across three conditions:

- **Baseline** — unmodified generation
- **Artist-nulled** — artist subspace removed
- **Random-nulled** — random subspace of equal rank removed (control)

If artist-nulling disrupts artist identity in the output audio significantly more than random-nulling, this supports a causal role for the encoded artist signal.

