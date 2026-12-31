# Classic DH vs ECDH — From Toy Math to Real TLS

> **Cryptography project** · Finite-field Diffie–Hellman · Elliptic-curve Diffie–Hellman · Discrete-log attacks · TLS 1.3

A hands-on comparison of **classic Diffie–Hellman (DH)** and **elliptic-curve Diffie–Hellman (ECDH)**. We start with small, transparent implementations, try to recover their private values with discrete-log algorithms, measure how the experiments scale, and finish by inspecting real TLS 1.3 handshakes generated with OpenSSL.

The central question is:

> **Why can X25519 use a 32-byte public key share while classic finite-field DH with `ffdhe3072` uses 384 bytes?**

This repository is an educational cryptography project. The toy implementations and attacks are deliberately small and insecure. **Do not use any code in this repository to protect real data.** The real TLS experiment uses OpenSSL's standard implementation, not our own cryptography.

---

## What we are building

| Part | Implementation | What we will demonstrate |
|---|---|---|
| Classic DH | Our own finite-field DH | Public values can be exchanged while both parties derive the same shared secret. |
| Toy ECDH | Our own elliptic-curve arithmetic over a small prime field | Point addition and scalar multiplication produce the same shared point for both parties. |
| DH attacks | BSGS and a small finite-field index-calculus experiment | Small finite-field discrete logarithms can be recovered. |
| ECDH attacks | BSGS and Pollard's rho | Small toy-curve private scalars can be recovered. |
| Benchmarks | Python benchmark runner and Matplotlib | Attack runtime changes as the group size increases. |
| Real TLS | OpenSSL TLS 1.3 + Wireshark | X25519 and `ffdhe3072` key shares can be compared in actual handshake traffic. |

### Expected final results

- [ ] A working classic-DH implementation and a working toy-ECDH implementation.
- [ ] Tests proving that both sides independently derive the same shared value.
- [ ] Small-key demonstrations of BSGS, Pollard's rho, and index calculus within their intended groups.
- [ ] Reproducible benchmark data and graphs of attack runtime versus group size.
- [ ] Two TLS 1.3 packet captures: one using X25519 and one using `ffdhe3072`.
- [ ] A comparison of public key-share size, total handshake traffic, and handshake time.
- [ ] A live demonstration that recovers a deliberately small toy private value.

---

## Table of contents

- [Background](#background)
- [Repository layout](#repository-layout)
- [Technology choices](#technology-choices)
- [Setup](#setup)
- [Run the project](#run-the-project)
- [Implementation modules and function contracts](#implementation-modules-and-function-contracts)
- [Benchmark methodology](#benchmark-methodology)
- [Real TLS 13 experiment](#real-tls-13-experiment)
- [What to inspect in Wireshark](#what-to-inspect-in-wireshark)
- [Security and interpretation notes](#security-and-interpretation-notes)
- [Milestones](#milestones)
- [Troubleshooting](#troubleshooting)
- [References](#references)

## Background

### Classic finite-field Diffie–Hellman

Alice and Bob agree on public parameters: a prime `p` and a generator `g`. They choose private exponents `a` and `b`, then exchange only their public values:

\[
A = g^a \bmod p, \qquad B = g^b \bmod p
\]

Each side computes the same shared value:

\[
K_A = B^a \bmod p = g^{ab} \bmod p
\]
\[
K_B = A^b \bmod p = g^{ab} \bmod p
\]

An observer sees `p`, `g`, `A`, and `B`, but should not be able to recover `a`, `b`, or the shared value for appropriately large parameters.

### Elliptic-curve Diffie–Hellman

For the toy ECDH implementation, we use points on a curve over a finite prime field:

\[
y^2 = x^3 + ax + b \pmod p
\]

Alice and Bob agree on a base point `G`, choose private scalars `a` and `b`, and exchange:

\[
A = aG, \qquad B = bG
\]

Both derive the same shared point:

\[
aB = bA = abG
\]

The real TLS experiment uses **X25519**, a standardized Diffie–Hellman function based on Curve25519. It is not the toy curve implemented in Python.

### Attacks included in the comparison

- **Baby-step Giant-step (BSGS):** a generic discrete-log algorithm with approximately square-root time and memory use in the group order.
- **Pollard's rho:** a generic discrete-log algorithm with approximately square-root expected work and much lower memory requirements; we use it for the toy elliptic-curve group.
- **Index calculus:** a family of finite-field discrete-log algorithms that can exploit the structure of finite fields. The project includes a deliberately small educational experiment, not a production-strength implementation.

## Repository layout

The project should follow this structure. The Python package is kept at the repository root so commands such as `python -m dh_lab.cli ...` work from the project directory without an editable install.

```text
 dh-vs-ecdh-tls/
 ├── README.md
 ├── requirements.txt
 ├── .gitignore
 ├── dh_lab/
 │   ├── __init__.py
 │   ├── cli.py
 │   ├── dh/
 │   │   ├── __init__.py
 │   │   └── finite_field.py
 │   ├── ecdh/
 │   │   ├── __init__.py
 │   │   ├── curve.py
 │   │   └── exchange.py
 │   ├── attacks/
 │   │   ├── __init__.py
 │   │   ├── bsgs.py
 │   │   ├── pollards_rho.py
 │   │   └── index_calculus.py
 │   └── benchmarks/
 │       ├── __init__.py
 │       ├── runner.py
 │       └── plotting.py
 ├── tests/
 │   ├── test_dh.py
 │   ├── test_ecdh.py
 │   ├── test_bsgs.py
 │   ├── test_pollards_rho.py
 │   └── test_index_calculus.py
 ├── configs/
 │   └── benchmark.json
 ├── scripts/
 │   └── tls/
 │       ├── generate_certificate.sh
 │       ├── run_x25519_server.sh
 │       └── run_ffdhe3072_server.sh
 ├── tls/
 │   └── certs/              # Generated locally; private keys are never committed
 ├── captures/               # Wireshark .pcapng files
 ├── data/                   # Raw CSV/JSON benchmark results
 └── plots/                  # Generated charts
```

Generated files in `tls/certs/`, `captures/`, `data/`, and `plots/` should be kept out of version control unless they are intentional project deliverables. Never commit a private key.

## Technology choices

| Tool | Choice | Purpose |
|---|---|---|
| Language | Python 3.14.x | Readable toy implementations, attack algorithms, and benchmarking. |
| Plotting | Matplotlib `3.11.2` | Generate benchmark graphs. |
| Testing | pytest `9.2.0` | Run unit and integration tests. |
| Real key exchange | OpenSSL CLI 3.0 or newer recommended | Run local TLS 1.3 handshakes using standard groups. |
| Packet inspection | Wireshark / TShark 4.x recommended | Capture and inspect TLS handshake messages. |
| Version control | Git | Track source code and project results. |

The Python dependencies are pinned in [`requirements.txt`](requirements.txt). Matplotlib `3.11.2` and pytest `9.2.0` both declare support for Python 3.14. Python 3.14 is the project baseline; the installed Python `3.14.7` is suitable. Use the same Python minor version when reproducing benchmark results. Record the exact patch version (for example, `3.14.7`) with each benchmark run.

Python 3.14 is selected because it is the newest supported Python series in your installed options and the pinned dependencies declare compatibility with it. Python 3.12 would also work, but is already in security-only maintenance; Python 3.14 remains in the regular bug-fix phase.

OpenSSL and Wireshark are system applications, not Python packages. Record their installed versions with the experiment results rather than trying to install them through `pip`.

## Setup

### 1. Install the required tools

Install:

- Python **3.14.x**
- Git
- OpenSSL **3.0+** recommended, with TLS 1.3 and the `X25519` and `ffdhe3072` groups available
- Wireshark (including TShark if command-line packet inspection is desired)

Check the versions. On macOS/Linux, select Python 3.14 explicitly with `python3.14`; on Windows, use the Python launcher with `py -3.14`.

**macOS / Linux**

```bash
python3.14 --version
openssl version -a
wireshark --version
# Optional:
tshark --version
```

**Windows PowerShell**

```powershell
py -3.14 --version
openssl version -a
wireshark --version
# Optional:
tshark --version
```

Check that OpenSSL knows both TLS 1.3 groups:

```bash
openssl list -tls1_3 -tls-groups
```

The output should include `X25519` and `ffdhe3072`. If either is missing, update your OpenSSL installation before running the TLS comparison.

### 2. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd dh-vs-ecdh-tls
```

Replace `<YOUR_REPOSITORY_URL>` with the URL of the GitHub repository after it has been created.

### 3. Create and activate a virtual environment

**macOS / Linux**

```bash
python3.14 -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell**

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 4. Install the pinned Python dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Verify the installed packages:

```bash
python --version
python -m pip freeze
```

`requirements.txt` pins the direct dependencies used by this project. The full `pip freeze` output records the resolved transitive dependencies for a particular machine. Save that output with benchmark metadata when exact environment reproduction matters.

## Run the project

> **CLI contract:** The commands below define the command-line interface the project implementation should provide. They become runnable as the corresponding modules and milestones are implemented. The OpenSSL commands in the TLS section are direct OpenSSL commands and can be run independently of the Python package.

Run all commands from the repository root with the virtual environment activated.

### Milestone A — Classic DH

Run the small worked example from the presentation:

```bash
python -m dh_lab.cli dh-demo --p 23 --g 5 --alice-secret 6 --bob-secret 15
```

Expected values:

| Value | Result |
|---|---:|
| `p` | 23 |
| `g` | 5 |
| Alice's public value `A` | 8 |
| Bob's public value `B` | 19 |
| Shared value on both sides | 2 |

The demo should print public parameters, public shares, and the matching shared value. It should not print private values unless an explicit verbose/teaching option is enabled.

Run DH tests:

```bash
pytest -q tests/test_dh.py
```

### Milestone B — Toy ECDH

The proposed classroom curve is:

```text
p = 17
a = 2
b = 2
G = (5, 1)
order(G) = 19
```

Run:

```bash
python -m dh_lab.cli ecdh-demo --curve classroom-17 --alice-secret 5 --bob-secret 7
```

The demo should print both public points and show that Alice and Bob derive the same shared point. It must handle the point at infinity and reject points that are not on the curve.

Run ECDH tests:

```bash
pytest -q tests/test_ecdh.py
```

### Milestone C — Discrete-log attacks

Run the educational attack suite:

```bash
python -m dh_lab.cli attack-demo --suite all
```

The suite should include:

- BSGS against a small finite-field DH public value.
- BSGS against a toy elliptic-curve public point.
- Pollard's rho against a toy elliptic-curve public point.
- The small finite-field index-calculus experiment.

Every recovered value must be verified by recomputing its public value. The attack routines should receive public parameters and public targets; the demonstration harness may know the original toy secret only so it can report whether the recovered value is correct.

Run attack tests:

```bash
pytest -q tests/test_bsgs.py tests/test_pollards_rho.py tests/test_index_calculus.py
```

### Milestone D — Benchmarks and graph

Run the benchmark matrix defined in `configs/benchmark.json`:

```bash
python -m dh_lab.cli benchmark --config configs/benchmark.json --output data/benchmarks.csv
```

Generate the graph from the saved measurements:

```bash
python -m dh_lab.cli plot --input data/benchmarks.csv --output plots/attack-runtime.png
```

The benchmark runner should save at least these columns:

```text
family,algorithm,group_order,group_bits,run,elapsed_seconds,iterations,success,timed_out
```

It should also save enough metadata to reproduce each case (exact toy parameters, Python version, operating system, CPU information, and random seed where relevant). Run multiple repetitions and use the median for the main plotted value.

### Milestone E — Full test suite

```bash
pytest -q
```

### One-command project demo (final milestone)

Once the command-line interface is complete, this should run the toy demonstrations and generate the benchmark graph:

```bash
python -m dh_lab.cli demo --all
```

The real TLS experiment remains a separate set of commands because it needs OpenSSL, a local certificate, and a packet capture tool.

## Implementation modules and function contracts

The names below are the proposed public function contracts. Keep the mathematical operations separate from command-line parsing so they can be unit-tested directly.

### `dh_lab/dh/finite_field.py`

| Function | Responsibility |
|---|---|
| `validate_parameters(p, g, q=None)` | Validate the prime modulus and generator/subgroup conditions used by the selected experiment. |
| `generate_private_key(q)` | Generate a private exponent in the permitted range. Use Python's `secrets` module for random demo secrets; use fixed values only in deterministic tests. |
| `compute_public_key(p, g, private)` | Return `g^private mod p`. |
| `compute_shared_secret(p, peer_public, private)` | Derive the shared finite-field value and validate the peer public value. |

### `dh_lab/ecdh/curve.py`

| Function | Responsibility |
|---|---|
| `is_on_curve(point, curve)` | Check whether a point satisfies the curve equation. |
| `point_add(left, right, curve)` | Add two curve points, including identity, doubling, and inverse-point cases. |
| `scalar_multiply(scalar, point, curve)` | Multiply a point using double-and-add. |
| `point_order(point, curve)` | Determine the order of a toy point for test/configuration purposes. |

### `dh_lab/ecdh/exchange.py`

| Function | Responsibility |
|---|---|
| `generate_keypair(curve, base_point, order)` | Generate a private scalar and corresponding public point. |
| `derive_shared_point(curve, peer_public, private)` | Compute the ECDH shared point and validate the received point. |

### `dh_lab/attacks/`

| Function | Module | Responsibility |
|---|---|---|
| `bsgs_discrete_log(...)` | `bsgs.py` | Recover a discrete logarithm in a finite group using baby steps and giant steps. |
| `pollards_rho_ecdlp(...)` | `pollards_rho.py` | Recover a toy elliptic-curve scalar using Pollard's rho and restart on unusable collisions. |
| `index_calculus_dlog(...)` | `index_calculus.py` | Demonstrate factor-base relation collection and linear algebra for small finite-field discrete logarithms. |

All attack implementations must verify a candidate before returning it. They must support bounded runs and return an explicit failure/timeout result instead of running indefinitely.

### `dh_lab/benchmarks/`

| Function | Responsibility |
|---|---|
| `run_benchmarks(config_path, output_path)` | Load benchmark cases, run repetitions with timeouts, and write raw CSV results. |
| `summarize_results(input_path)` | Calculate medians and spread without discarding failed or timed-out runs. |
| `plot_results(input_path, output_path)` | Generate a labeled graph from saved raw results. |

## Benchmark methodology

The graph is only meaningful if the experiment is fair and reproducible.

- Use several toy group orders for each mathematical family.
- Benchmark BSGS on both finite-field DH and toy ECDH to compare a generic discrete-log method on both groups.
- Benchmark Pollard's rho on toy ECDH.
- Benchmark index calculus on the finite-field DH cases where the selected finite field and factor base make the method applicable.
- Separate parameter/key generation time from attack time.
- Run each case multiple times; report median runtime and show spread where possible.
- Record timeouts as timeouts. Do not plot them as if they were measured completion times.
- Apply documented time and memory limits.
- Save raw measurements before plotting so graphs can be regenerated.
- Keep group order/size visible on the x-axis. State whether size means modulus bit length, subgroup-order bit length, or number of group elements.

**Do not compare unlike measurements as if they were equivalent.** BSGS and Pollard's rho are generic attacks with square-root behavior. Index calculus takes advantage of finite-field structure and can have a different asymptotic profile. The project's intended conclusion is that suitable finite-field attacks can outperform generic elliptic-curve attacks as parameters grow, but the graph must show the actual measured result for the chosen toy cases. Never adjust or omit data merely to force that conclusion.

## Real TLS 1.3 experiment

This experiment compares the TLS 1.3 key-share sizes for:

- **X25519:** 32-byte public key share.
- **`ffdhe3072`:** 384-byte finite-field public key share (3072 bits = 384 bytes).

These sizes refer to the public key-share payload itself, not the complete TLS extension, TLS record, or handshake.

### 1. Create a local test certificate

From the repository root:

```bash
python -c "from pathlib import Path; Path('tls/certs').mkdir(parents=True, exist_ok=True)"
openssl req -x509 -newkey rsa:2048 -sha256 -nodes -days 7 -keyout tls/certs/server.key -out tls/certs/server.crt -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

This creates a short-lived self-signed certificate for local testing. The private key is `tls/certs/server.key`; keep it local and never commit it.

### 2. Capture the X25519 handshake

Start Wireshark first and begin capturing on the loopback interface:

- Linux: usually `lo`
- macOS: usually `lo0`
- Windows: the Npcap loopback adapter

In **Terminal 1**, start a local server that permits only X25519 for this test:

```bash
openssl s_server -accept 127.0.0.1:4433 -cert tls/certs/server.crt -key tls/certs/server.key -tls1_3 -groups X25519 -www
```

In **Terminal 2**, connect with a client constrained to the same group. The client prints a brief handshake summary; stop it with `Ctrl+C` after the handshake completes:

```bash
openssl s_client -connect 127.0.0.1:4433 -servername localhost -CAfile tls/certs/server.crt -verify_hostname localhost -verify_return_error -tls1_3 -groups X25519 -brief
```

Stop the capture and save it as:

```text
captures/tls13-x25519.pcapng
```

### 3. Capture the `ffdhe3072` handshake

Stop the first server. Start a new server in **Terminal 1** using `ffdhe3072`:

```bash
openssl s_server -accept 127.0.0.1:4433 -cert tls/certs/server.crt -key tls/certs/server.key -tls1_3 -groups ffdhe3072 -www
```

In **Terminal 2**, use the matching client group. Stop the client with `Ctrl+C` after the handshake completes:

```bash
openssl s_client -connect 127.0.0.1:4433 -servername localhost -CAfile tls/certs/server.crt -verify_hostname localhost -verify_return_error -tls1_3 -groups ffdhe3072 -brief
```

Save this capture as:

```text
captures/tls13-ffdhe3072.pcapng
```

The server and client are both constrained to the same group to make the experiment unambiguous. Confirm the negotiated group in the handshake; do not rely only on the command-line arguments. The OpenSSL server remains running until you stop it with `Ctrl+C`.

### 4. Record the negotiated connection and tool versions

For each run, save:

```bash
openssl version -a
python --version
python -m pip freeze
wireshark --version
```

Also record the selected group, TLS version, cipher suite, date/time, operating system, and the method used to measure elapsed time. Repeat the connection several times and report the median handshake duration.

### 5. Compare data

Create a results table similar to this:

| Measurement | TLS 1.3 + X25519 | TLS 1.3 + `ffdhe3072` |
|---|---:|---:|
| Public key-share payload | 32 bytes | 384 bytes |
| TLS version | 1.3 | 1.3 |
| Negotiated group | X25519 | ffdhe3072 |
| Total handshake bytes | Measure from capture | Measure from capture |
| Handshake duration | Median of repeated runs | Median of repeated runs |

Measure total handshake traffic from the packet capture, using the same counting method for both runs. Keep it separate from the key-share payload size: certificates, protocol extensions, TLS record framing, and other handshake messages contribute to the total.

## What to inspect in Wireshark

Use this display filter to find the ClientHello and ServerHello messages:

```text
tls.handshake.type == 1 || tls.handshake.type == 2
```

Expand the relevant packet details:

1. **ClientHello** → `Extension: key_share` → inspect the client's public key share.
2. **ServerHello** → `Extension: key_share` → inspect the server's selected share.
3. Confirm that the named group is `x25519` in the first capture and `ffdhe3072` in the second.
4. Compare the key-exchange payload length, not the size of the complete packet or extension.
5. Use packet details or TShark field output to count handshake bytes consistently for both traces.

If Wireshark does not decode the traffic as TLS, confirm that you captured the correct loopback interface and that the connection actually completed. The handshake is not encrypted in a way that hides the ClientHello and ServerHello key-share metadata; later application traffic is encrypted.

## Security and interpretation notes

- **DH/ECDH is key agreement, not message encryption.** A key derivation function such as HKDF is used to derive traffic keys from the shared secret in real protocols.
- **Unauthenticated DH is vulnerable to man-in-the-middle attacks.** TLS authenticates the server and binds the handshake to its identity.
- **Forward secrecy uses ephemeral key shares.** Temporary private values are generated for a connection and discarded after use.
- **Validate received public values.** The toy implementations should reject malformed or out-of-range values and points that do not belong to the selected curve/group.
- **Toy parameters are intentionally breakable.** Never use the classroom prime or toy curve with real data.
- **Python is not a constant-time cryptographic implementation environment.** The custom algorithms are for understanding mathematics, not production security.
- **The TLS result is not a benchmark of Python DH versus Python ECDH.** It is a comparison of actual OpenSSL TLS 1.3 handshakes and their negotiated key shares on the test machine.
- **Quantum risk:** a sufficiently capable fault-tolerant quantum computer running Shor's algorithm would threaten both finite-field DH and elliptic-curve discrete-log systems. This project does not implement quantum attacks.

## Milestones

Track implementation progress here:

### A — Classic DH

- [ ] Create package structure and virtual environment.
- [ ] Implement finite-field DH and parameter validation.
- [ ] Pass the `p=23`, `g=5`, `a=6`, `b=15` worked example.
- [ ] Add unit tests and the `dh-demo` command.

### B — Toy ECDH

- [ ] Implement modular inverse and curve validation.
- [ ] Implement point addition, doubling, inverse points, and point at infinity.
- [ ] Implement scalar multiplication and base-point order checks.
- [ ] Implement ECDH and the `ecdh-demo` command.
- [ ] Add unit tests for curve arithmetic and shared-point equality.

### C — Attacks

- [ ] Implement BSGS for finite-field and elliptic-curve groups.
- [ ] Implement Pollard's rho for the toy elliptic-curve group.
- [ ] Implement the small finite-field index-calculus experiment.
- [ ] Verify all recovered secrets and add bounded execution/restart behavior.
- [ ] Complete the `attack-demo --suite all` command.

### D — Benchmarks

- [ ] Create `configs/benchmark.json` with the experiment matrix.
- [ ] Implement repeated timed runs, timeouts, and CSV export.
- [ ] Record environment and parameter metadata.
- [ ] Generate the runtime-versus-group-size graph from raw CSV data.
- [ ] Explain the results and any limitations without manipulating the data.

### E — Real TLS and Wireshark

- [ ] Confirm OpenSSL supports TLS 1.3, X25519, and `ffdhe3072`.
- [ ] Generate a local certificate and private key.
- [ ] Capture a TLS 1.3 X25519 handshake.
- [ ] Capture a TLS 1.3 `ffdhe3072` handshake.
- [ ] Verify the negotiated group in both captures.
- [ ] Compare key-share bytes, total handshake bytes, and median duration.

### F — Final demonstration

- [ ] Run the complete test suite.
- [ ] Regenerate graphs from saved measurements.
- [ ] Prepare a short live demonstration that cracks a small toy key.
- [ ] Ensure both packet captures and experiment metadata are available.
- [ ] Rehearse the explanation of toy results versus real TLS behavior.

## Troubleshooting

### `openssl list -tls1_3 -tls-groups` does not show a required group

Update OpenSSL to a build that supports TLS 1.3 and the required group. Some operating systems ship multiple OpenSSL installations; check which executable is first in your `PATH` using `which openssl` (macOS/Linux) or `where.exe openssl` (Windows).

### The client and server cannot agree on a group

Make sure both commands specify the same group and that your OpenSSL build lists it as a TLS 1.3 group. Also ensure the server from the previous test has been stopped before starting the next one.

### The certificate verification fails

Use the generated local certificate in `-CAfile` and keep `-servername localhost` and `-verify_hostname localhost`. Recreate the certificate if its Subject Alternative Name is missing. Do not disable certificate verification just to make the test pass.

### No packets appear in Wireshark

Select the loopback interface (`lo`, `lo0`, or the Npcap loopback adapter), start the capture before running the client, and check that the client connects to `127.0.0.1:4433`.

### Benchmarks vary between runs

Record the machine and runtime environment, increase repetitions, report medians and spread, close unrelated CPU-heavy applications, and keep the same timeout and measurement procedure across cases.

## References

- Diffie, W. and Hellman, M. (1976). [New Directions in Cryptography](https://doi.org/10.1109/TIT.1976.1055638). *IEEE Transactions on Information Theory*, 22(6), 644–654.
- Krawczyk, H. and Eronen, P. (2010). [RFC 5869 — HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869).
- Rescorla, E. (2018). [RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446).
- Langley, A., Hamburg, M. and Turner, S. (2016). [RFC 7748 — Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748).
- NIST. [SP 800-57 Part 1 Rev. 5 — Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final).
- OpenSSL. [TLS supported groups / `-groups` configuration](https://docs.openssl.org/3.4/man3/SSL_CONF_cmd/).
- Python. [Status of Python versions](https://devguide.python.org/versions/).
- Matplotlib. [PyPI package and release history](https://pypi.org/project/matplotlib/).
- pytest. [PyPI package and release history](https://pypi.org/project/pytest/).

---

**Project type:** Educational / academic cryptography project  
**Primary language:** Python 3.14  
**Real-world experiment:** OpenSSL TLS 1.3 + Wireshark
