# ViterbiHMM

**Computational Biology Assignment**  
**Topic:** Hidden Markov Models and the Viterbi Algorithm  
**Student:** Chirag | Roll No: 24114027

---

## Overview

This repository implements a **Hidden Markov Model (HMM)** for gene finding in DNA sequences, and the **Viterbi Algorithm** to find the most probable hidden state path for a given nucleotide sequence.

The HMM models three biological regions:
- **Exon (E)** — protein-coding region
- **5' Splice Site (5)** — transition from exon to intron
- **Intron (I)** — non-coding region

---

## HMM Structure

### States
| Symbol | State | Description |
|---|---|---|
| `s` | Start | Silent start state |
| `E` | Exon | Protein-coding region |
| `5` | 5' Splice Site | Exon-intron boundary |
| `I` | Intron | Non-coding region |
| `e` | End | Silent end state |

### Transition Probabilities
| From \ To | s | E | 5 | I | e |
|---|---|---|---|---|---|
| s | 0.0 | 1.0 | 0.0 | 0.0 | 0.0 |
| E | 0.0 | 0.9 | 0.1 | 0.0 | 0.0 |
| 5 | 0.0 | 0.0 | 0.0 | 1.0 | 0.0 |
| I | 0.0 | 0.0 | 0.0 | 0.9 | 0.1 |
| e | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

### Emission Probabilities
| State | A | C | G | T |
|---|---|---|---|---|
| E | 0.25 | 0.25 | 0.25 | 0.25 |
| 5 | 0.05 | 0.00 | 0.95 | 0.00 |
| I | 0.40 | 0.10 | 0.10 | 0.40 |

---

## Viterbi Algorithm

The Viterbi algorithm finds the most probable hidden state sequence given an observed sequence, using dynamic programming.

### Formula
$$v(k, t) = \max_{j} \left[ v(j, t-1) + \log A(j,k) + \log B(k, o_t) \right]$$

Where:
- $v(k, t)$ = best log-probability of reaching state $k$ at position $t$
- $A(j, k)$ = transition probability from state $j$ to state $k$
- $B(k, o_t)$ = emission probability of observing $o_t$ from state $k$

### Steps
1. **Initialization** — fill column 0 using transition from start state
2. **Recursion** — fill each cell using `calculate_prob_for_a_node()`
3. **Traceback** — recover the best path from `viterbi_trace_matrix`

---

## Query Sequence & Result

**Input:** `CTTCATGTGAAAGCAGACGTAAGTCA`

**Best state path:** `EEEEEEEEEEEEEEEEEEEEEEEEEE`

The HMM determines the entire sequence is most likely an **Exon** — no strong splice site signal (GT) was detected to trigger a transition to the intron state.

---

## Files

| File | Description |
|---|---|
| `ViterbiHMM.ipynb` | Main Jupyter notebook with full implementation |

---

## Requirements

- Python 3.x
- numpy

```bash
pip install numpy
```

---

## References

- Durbin et al., *Biological Sequence Analysis* (Cambridge University Press)
- Rabiner, L.R. (1989). A tutorial on hidden Markov models
