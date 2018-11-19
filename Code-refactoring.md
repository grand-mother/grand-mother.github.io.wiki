# Cleaning of the GRAND software

_This is a preliminary brainstorming on the cleaning and re-organisation of the
GRAND software_

### Why?
The code has become messy ... We had to crush lines for the white paper. We
didn't really gather and discuss about the software organization.

**But now it seems to be the right time to clean up things** _before getting
farther ..._ Let us decide how all together.


## Statistics

Below is a summary of the number of lines of codes in our GitHub repositories.

| Language             | Files   | lines     |
|----------------------|---------|-----------|
| ~~Fortran 77~~       | ~~287~~ | ~~39629~~ |
| **Python**           | **128** | **18803** |
| C++                  |    10   |  3017     |
| C                    |     7   |  1782     |
| Bourne Shell         |    12   |   462     |
| C/C++ Header         |     9   |   421     |
| Markdown             |    15   |   260     |
| JSON                 |     9   |   124     |
| make                 |     7   |   103     |
| CSS                  |     1   |    73     |
| TeX                  |     1   |    59     |
| HTML                 |     1   |    59     |

The most used language seems to be FORTRAN. However this is due to a single
library (PORT) that is included in the `reconstruction` source, and wasn't
actually developed by us. It must also be taken into account that some
languages are more verbose than others. As a result, it can be seen that most of
our code is written in **Python**. Which raises the following questions:

```
Are we all confident with Python? Would you prefer another high level language?
```

Python provides fast development cycles but at the cost of bad cpu
performances.  Nevertheless, it is easily interoperable with C or C++, in order
to speed up critical parts. Note that there are newcomers on the scene, e.g.
Go standing in the middle between Python and C. However Python is a very mature
language now, with tons of readily available packages for almost anything.
> We probably don't want to learn a new language now, anyway. Do we? Neither
> would we re-implement all of our code. Would we?

In the following, let us assume that **Python** is indeed a common choice and
let us focus on it.

## Some points that we could improve on

### Code quality

Four main topics have been identified so far in order to improve our code base
quality:

- **Modularity** : be `Pythonic`. Let us isolate the various functionalities of
  our code in packages and modules.
  > Currently most python code is `scripts`, sometimes re-implementing the same
  > functionalities. Being more modular would allow to test tools individually
  > and to share them.

- **Standardisation** : be `Pythonic` again. Let us use the same conventions,
  units, coding-style, and algorithms.

- **Documentation** : sharing codes requires to document it, e.g. using
  Python Docstrings for public functions.
  > We need a general documentation / tutorial as well

- **Testing** : this might seem useless, but unit testing often allows to spot
  basic mistakes.
  > GitHub provides several Continuous Integration (CI) tools for triggering
  > tests whenever a new commit occurs.


### Data format

In addition, we need to think more about the **data format(s)** that we use in
order to exchange and store our (temporary) results. One can identify 3 main
problematics:

- **Compactness** : the more compact the data, the less storage we need to
  request / maintain. The faster as well the download and sharing.
  > This can be partially solved by compressing the data when storing. Though it
  > implies extra CPU at usage, for the de-compression.

- **Readability** : access to the data should be simple and clear in the code,
  e.g. `particle.energy` rather than `p[0]`.
  > Again, we could add a software layer in order to expose the data clearly
  > though the data format isn't, e.g. by providing a generic `Particle` class
  > in the later example.

- **Access time** : for large data volumes, disk access times are the
  bottleneck, slowing down the processing.
  > Adding extra CPU in this case, e.g. decompression, etc ... further
  > increases the access time.

_These 3 points can hardly be optimal all 3 together._ We need to make
compromises, or to define priorities.


# Propositions for the code refactoring

_We should keep things simple and minimise extra technical developments. We can
not afford this, time-wise. Since most of our code is in Python it would be good
if we can use standard tools from the Python community, rather than implementing
our own ones._

## Physical conventions

The input and output of all public routines **must** be in the GRAND frame and
with GRAND Physical units. Internally other conventions can be used within a
package, as long as their are not exposed to the GRAND software chain. This must
however be documented within the code. For example, an explicit reference can be
added to a variable name, as: `distance_yd`, for a distance in yards.

The GRAND frame was defined in a [separate
document](https://github.com/grand-mother/simulations/blob/master/GRANDAngularConventions.pdf).
The angular convention is currently being discussed though.

The system of units has to be defined. A proposal is to use
[SI](https://en.wikipedia.org/wiki/International_System_of_Units) units, except:

- (Particle) energy that would be in GeV (or eV?)
- angles, in degree.

## A common framework

We would benefit from a common framework / package structure for developing, 
distributing and running the code. This would provide:

- Uniformity of Python packages, by using a common structure / template.
  > It looks better. Also, it can be used to enforce coding styles,
  > control data exchanges between packages, etc.

- Easy / automatic installation for new comers, or whenever you crashed your
  hard drive.
  > It should be easy, really. We don't want the majority of us to spend (loose)
  > time with this.

- Common hardware optimizations e.g. when using numpy linear algebra routines.
  > This would be done by the `installer` and should be transparent to most
  > GRAND developers.

- Reproducibility of results, by tagging the packages used and recording the
  steering parameters.
  > Hard coded parameters should be tracked and exposed.

In addition, we must decide on the following points if our common frame, even
so our framework is simply the vanilla Python console.

### Python version

Our code should conform to at least one version of Python. Which one would you
prefer?

- Python 2.7
  > Pros: it is readily available on must Linux distributions. Cons: it might
  > lack some flashy new features. Which ones?
- Python 3.X?
  > It has these flashy new features. Cons: it might require extra installs.
  > Though this is already the case for some low level packages, e.g. DANTON /
  > RETRO, etc..

Shall we support multiple Python versions?
> This would add some technical complexity. Probably we don't want that. There
> must be a strong benefit if we do. E.g. portability (Python 2.7) together
> with performances (Python 3.x? whenever available)

Note that it is also possible to embed our own/custom version of Python within
our framework, e.g. for portability together with some specific performance
optimisations.
> Dirac does this for example, on the grid, in order to run from a common basis.
> Python might actually differ depending on the install options. But we
> probably don't need that right now. Do we?

### Supported OS

Our packages must run smoothly on Linux variants and OSX at least. Is there
anyone eager for Windows support as well?

### Versioning & distributing

Currently we use GitHub in order to share code. This is nice when developing.
However, it can be dangerous when we come to production since we operate local
versions / branches of the packages, not necessarily up to date.

Within the `git` world, tracing dependencies can be addressed by using
`submodules`. For example, a top package stores references to its dependencies
as git tags. However, the `submodules` can be overridden locally, e.g. by a
developer patching a bug etc. 

In the Python world, a popular and efficient package manager is
[PyPi](https://pypi.org).  It provides easy install, without root privileges,
using `pip --user`. It handles dependencies between packages as well. PyPi has a
strict versioning Policy. Every upload **must** have a unique version number.
> We could use PyPi as a basis for the distribution and installation of the
> GRAND software. Doing so would enforce traceability when reaching
> production. It would also enforce documenting and describing our packages.
> It **should** however integrate well with GitHub for our developments, i.e.
> it must not bother us too much. 

### Documentation

We could integrate auto-doc tools in our framework, e.g. using Sphinx. The
documentation would then be exposed online. Using GitHub CI could allow to
automate the doc update when new commits occur.

Having a shared documentation, available online, could be more stimulating. Also
it would allow to cross-check the coverage of the documentation.

### Unit testing

We need validation tools, not only at the top level i.e. by checking if the
final result meets our expectations. A minimal & systematic way to do this is
by adding unit tests for every public function of the package. Doing so might
look dull. It is true in 95% of the cases. However, it allows to spot the
remaining 5% stupid mistakes. Combined with coverage reports -generated
automatically with GitHub CI tools- it provides a summary of what part of the
code have actually been checked.

Exposing these coverage & test results publicly, e.g. on a web page, could be
stimulating as well.

It would be good that our common framework, at least, integrates a simple
mechanism for unit testing. Even so it would be seldom used in the development
phases where there are more exciting things to do.

## List of packages

A possible re-organization of the code could be as following:

- Simulation
  - Neutrino simulation : [RETRO](https://github.com/grand-mother/retro)
    package, in C. One must provide Python bindings as well.

  - Radio field computation
    - Radiomorphing : [radiomorphing](https://github.com/grand-mother/radiomorphing)
      package. Needs some clean-up. But the main frame is already there.
    - A ZhaireS interface layer, for steering and formating results according to
      GRAND conventions.
    - Other interfaces ? E.g. for radiomorhorphing @ ForHL1 ? Currently this is
      done as a separate branch.

  - Detector response
    - E field to voltage conversion (NEC?), taking ground into account.
    - Electronics : filtering & digitisation. 
    - Noise / background injection.

  - Steering
    - We miss a high level simulation framework, e.g with a configuration card,
      allowing to run the full chain. Or parts of it. This framework would
      also filter the simulated data, according to trigger conditions etc.

- Reconstruction & analysis
  - Reconstruction
    - Shower reconstruction. There is some preliminary package from trend for
      direction [`reconstruction`](https://github.com/grand-mother/reconstruction).
    - Neutrino reconstruction. This requires a specific work and package.
    - A generic signal reconstruction : for real data and background analysis.

  - Steering
    - Again, we miss a generic framework for analysis. Currently this
      is scripty, e.g. in [retro-ccin2p3](https://github.com/grand-mother/retro-ccin2p3).
      > It would be nice to have a common frame for analysing (simulated) data,
      > whatever the level of detail of the simulation.

- Utilities
  - Geophysical data access
    - Topography : the [grand-tour](https://github.com/grand-mother/grand-tour)
      package provides access to DEMs from Python, using the TURTLE library,
      and GRAND conventions.
    - Geomagnetic field : [GULL](https://niess.github.io/gull) is a C library
      providing access to world wide models, e.g. IGRF 12. It is used in
      DANTON for example. We miss a Python encapsulation, e.g. using ctypes.

  - Mathematics
    - We need a common package for frame transforms between usual cases. E.g.
      GRAND convention, geographic one, antenna local, geomagnetic alligned,
      etc ...
      > This can be the bottleneck in some applications, e.g. radiomorphing.
      > It should be optimized, e.g. implemented in C.

  - GRAND data access
    - We need an interface layer for reading / writing from / to GRAND data
      formats.
      > The various data formats need to be refined. Can we use a single /
      > generic format?

  - Processing
    - Xmax computation
    - Signal filtering : standardisation using numpy / scipy for example

  - Templates
    - One or more template package integrating the technical functionalities
      in order to conform to our common framework.
      > Typically a base folder layout with default / prefilled mandatory files.
      > Links / installer for common management tools could also be provided,
      > E.g. for properly uploading to PyPi, generating the doc, unit testing,
      > etc.


## Coding style

A popular coding style, originally from the Python creator and used in the
Python source, is [PEP8](https://www.python.org/dev/peps/pep-0008/).  Following
this would not hurt. In addition there are tools allowing automatic
re-factorisation, like [autopep8](https://pypi.org/project/autopep8/):
```bash
pip install --user autopep8
```

In brief:
- Camel case notation (~~YourMegaClassInstance.MyHyperMegaFunction~~) is
  reserved to class and type names. The humble notation is used instead for
  all other cases, i.e. `instance.do_this()`, but `instance = NotAnyClass()`.

- Indentation is 4 **spaces** (no tabs) and lines break at 80 characters (72
  for comments). Continued lines follow specific alignment rules.


## Data models

We need to specify data models for the following use cases:

- A GRAND event
  - A collection of sampled traces with antenna(s) and start time(s)
  - Antenna calibration data
    > What data do we need? Gain, frequency response, ... ?
  - Antenna background / mini-bias data
    > What summary information do we store? A PSD?

- A simulation event
  - A shower candidate, including its tau decay and neutrinos ancestors (i.e.
    the associated flux)
    > Currently this is done in JSON, using string keys for top level categories
    > but array indices for sub-categories, in order to avoid spamming strings
    > within the data. This however makes the data access unclear.

