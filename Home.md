# notes

API seems weird, seems to be:

```python
src = MCNPInput(in_path)
src.read()
dst = PhitsInput()
dst.from_input(src)
dst.write_phits(path_out)
```

why is `PhitsInput` being created empty then overwritten with the MCNP data.  why not:

```python
src = read_mcnp(in_path)
write_phits(src, out_path)
```

## Monte Carlo codes

* **MCNP** - https://mcnp.lanl.gov/ (Monte Carlo N-Particle) "general-purpose transport of many particles including neutrons, photons, electrons, ions, and many other elementary particles, up to 1 TeV/nucleon"
  * https://mcnp.lanl.gov/manual.html
  * see Serpment site for example data files

* **Serpent** - https://serpent.vtt.fi/ "three-dimensional continuous-energy neutron and photon transport code"
  * https://serpent.vtt.fi/mediawiki/index.php/Input_syntax_manual
  * https://serpent.vtt.fi/mediawiki/index.php/Validation_and_verification
  * https://serpent.vtt.fi/mediawiki/index.php/Category:Example_input_files

* **OpenMC** - https://openmc.org/ "community-developed Monte Carlo neutron and photon transport code"

* **PHITS** - https://phits.jaea.go.jp/  (Particle and Heavy Ion Transport code System) "transport of all particles over wide energy ranges"

* **FLUKA** https://fluka.cern/ (FLUktuirende KAskade) "interaction and transport of hadrons, leptons, and photons from keV to cosmic ray energies in any material"

# task list

## small

* [x] fix up flake issues
* [x] convert tests to use `pytest`
* [x] use more f-strings
* use idiomatic array initialisation (e.g. `x = [a,b,c]` instead of `x = [0] * 3; x[0] = a; x[1] = b; x[2] = c`)
* use numpy better, e.g. lots of manual matrix algebra that takes many lines would be much shorter
* pass strings to `logging` module better
* drop the `Card` base class: it doesn't seem to do anything and the only method it provides (i.e. `__str__`) is broken
* change `Enum` usage in `ParticleNames.py` to just use human names as the value.  would mean that the `particleToGeneric` method would become trivial, and the associated busy work of maintaining `UnitTestParticle` could mostly disappear
* try and reduce mutation of state
* swap from `__` "private" methods to a single `_` — seems to be trying to force a coding style onto a language that isn't natural

## intermediate

* refactor MCNP line continuation handling out
* more tests
  * pull demo files from internet where possible (Serpent has a few)
  * more unit tests covering input and output of each file type
  * maybe some automatic end-to-end tests:
    * e.g. check that format A => A gives the same output as A => B => A

## large

* finish Serpent input support
* add support for more input file types: OpenMC, Phits, and Fluka

## potentially controversial

* add type hints?
