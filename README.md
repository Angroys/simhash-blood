# simhash-blood: a port of the Python library simhash in Blood

simhash-blood is an independent port of part of the Python library [simhash](https://github.com/1e0ng/simhash) 2.1.2 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: fingerprints that show which texts are nearly the same. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/text.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`Simhash` of a text, of a list of features or of features with weights, with 8 to 128 bits, and `distance`

**Limits:** No `SimhashIndex`, no other pattern (`reg`) or `hashfunc`, and only whole weights from 0 to 2^32 - 1. It refuses letters newer than Unicode 14 and the few texts where the lower case of a Greek capital sigma is unclear.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/simhash-blood.git
cd simhash-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("simhash")
```

## Tests

4 tests in Blood, and 455 cases with the same result as the original. The port refused 4 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Fingerprint 10 texts of 200 words | 11.8 | 1.16 | 10 times faster |
| Fingerprint a text of 2000 words in many scripts | 10.9 | 1.49 | 7.3 times faster |
| Fingerprint 10 lists of 150 features | 2.4 | 0.578 | 4.2 times faster |
| Compare 399 pairs of fingerprints | 0.97 | 0.44 | 2.2 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

The original simhash already uses compiled code, and that is what the port was compared with.

## Questions

### Can simhash-blood replace the Python library simhash?

Only for the part it covers: `Simhash` of a text, of a list of features or of features with weights, with 8 to 128 bits, and `distance`. No `SimhashIndex`, no other pattern (`reg`) or `hashfunc`, and only whole weights from 0 to 2^32 - 1. It refuses letters newer than Unicode 14 and the few texts where the lower case of a Greek capital sigma is unclear. For input it does not cover it stops with an error. You build it yourself, and importing simhash still loads the original.

### Is simhash-blood faster than simhash?

In the main task (Fingerprint 10 texts of 200 words) this project measured 11.8 ms for the original and 1.16 ms for the Blood version, which is 10 times faster. No measured task was slower.

### Does simhash-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
