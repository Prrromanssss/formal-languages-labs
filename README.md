# formal-languages-labs

Laboratory works for the formal language theory course at BMSTU. The theory is in the reports, the checks are written in Rust.

| Lab | Topic | Checks |
| --- | --- | --- |
| [lab1](lab1) | String rewriting system: termination, confluence, Knuth–Bendix completion, minimal system and invariants | Fuzzing and metamorphic testing |
| [lab2](lab2) | One language as an NFA, a DFA, a minimal DFA, an alternating automaton and an extended regex | Fuzzing: all of them must agree on random words |

Reports are in Russian. Automata are stored as Graphviz files in `dot` and as pictures in `img`.

## Run

Every check is a separate Cargo project:

```
cd lab2/fuzzing
cargo run
```
