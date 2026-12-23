# MLPE: Multilayer Perceptron Equalizer for GNU Radio

MLPE is a small neural-network channel equalizer that runs as an Embedded Python Block in GNU Radio. It learns online, using PyTorch: each time a known preamble arrives, the network takes a training step on it, then uses the updated weights to equalize the received symbols.

The repository contains the block and a QPSK simulation that tests it over a fading multipath channel.

## Requirements

- GNU Radio 3.10 with QT GUI support (the flowgraph was made with 3.10.10.0)
- NumPy
- PyTorch (the block runs on the CPU)

PyTorch must be installed for the same Python interpreter that GNU Radio uses. To check:

```bash
python3 -c "import torch; from gnuradio import gr; print(torch.__version__, gr.version())"
```

## Running the simulation

```bash
git clone https://github.com/lorenzopicinin/mlpe.git
cd mlpe
gnuradio-companion projetoDSPII.grc
```

**Before the first run**, set the output path of the **File Sink** block. It is `/dev/pts/0`, which prints the decoded text to one specific terminal. Run `tty` in the terminal where you want the text and use the path it prints, or use a regular file path.

Then press **Run** in GNU Radio Companion. To run without it, change the path in `projetoDSPII.py` as well and start:

```bash
python3 projetoDSPII.py
```

### What you will see

| Display | Shows |
| --- | --- |
| Entrada do Filtro TX | Transmitted QPSK symbols |
| Saída do Canal | Received symbols after the channel and matched filter |
| Saída Equalizador | Symbols after the MLPE |

The decoded text goes to the File Sink. The transmitter repeats a 52-character preamble followed by `Teste QPSK...`. If the text is garbled, adjust the `sym_dly` slider, which delays the received **bits** to realign them into bytes. The `alpha` slider is not connected to anything.

## Simulation chain

```text
preamble + message → QPSK mapper → RRC filter (×10) → dynamic channel
                                                            │
text ← pack bits ← bit delay ← slicer ← soft decoder ← MLPE ← RRC filter (÷10)
```

| Setting | Value |
| --- | --- |
| Channel sample rate | 5 MS/s (`interp` × `bb_rate`) |
| RRC roll-off | 0.3 |
| Fading | Rayleigh, 1 Hz maximum Doppler, 8 sinusoids |
| Path delays | 0, 0.1 and 1.3 samples |
| Path magnitudes | 1, 0.99 and 0.97 |
| Noise amplitude | 0.2 |
| Frequency and sample-rate offset | Random drift, 0.01 Hz standard deviation, 1 kHz limit |

The flowgraph also contains disabled blocks: a decision feedback equalizer (LMS) for comparison, an EVM measurement, and a simple additive-noise channel.

## How the equalizer works

For each received symbol, the network sees that symbol and the previous nine, as 20 real values (I and Q), and outputs one equalized symbol:

```text
20 inputs → 16 (tanh) → 8 (tanh) → 2 outputs (I, Q)
```

It has 490 trainable parameters. When the block finds a stream tag matching `tag_key`, it takes one SGD step on the symbols that follow, with mean squared error against `training_sequence` as the loss (learning rate 0.05, momentum 0.5).

### Block parameters

| Parameter | Description |
| --- | --- |
| `training_sequence` | Known complex symbols to train against. In the simulation, the 208 QPSK symbols of the preamble. |
| `tag_key` | Key of the stream tag that triggers training. In the simulation, `"training_start"`. |

The input and output are both complex streams at one sample per symbol.

### Using it in another flowgraph

1. Add a **Python Block** in GNU Radio Companion and paste in the contents of `projetoDSPII_epy_block_0.py`.
2. Feed it one sample per symbol, after matched filtering and symbol timing.
3. Tag the start of each preamble and set the two parameters above.

If you change the preamble, update `training_sequence` to match. Network size and optimizer settings are in the block's source code.

## Limitations

- The weights start out random and are not saved, so every run learns from scratch.
- If a preamble is split across two processing buffers, only the part in the first buffer is used for training.
- The last 20 symbols of each training window are left out of the loss.
- The simulation has no timing or carrier recovery.

## Files

| File | Contents |
| --- | --- |
| `projetoDSPII.grc` | GNU Radio Companion flowgraph, including the source of the MLPE block |
| `projetoDSPII.py` | Python program generated from the flowgraph |
| `projetoDSPII_epy_block_0.py` | MLPE block, generated from the flowgraph |

Make changes in the `.grc` file through GNU Radio Companion. It overwrites both Python files when it generates the flowgraph.
