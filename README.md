# C++26 reflection libraries, and rules that can be proved in Lean 4

Two lines of work: C++26 libraries that remove boilerplate, and experiments in writing models and business rules in Lean 4.

## C++26 libraries built on reflection

This is a family of small libraries that use C++26 reflection, annotations and template metaprogramming (boost mp11) to remove boilerplate: names are not registered twice, function names are not typed by hand, and many mistakes are caught by the compiler. The libraries use modules.

All the C++26 libraries are released into the public domain under [The Unlicense](https://unlicense.org/).

## Where to start

| If you want to... | Go to |
|---|---|
| Call NVIDIA NPP or Intel IPP without decoding function names | [ImageUtils26](https://github.com/excubiteur/ImageUtils26) |
| Write a GStreamer plugin as a plain C++ class | [GstUtils26](https://github.com/excubiteur/GstUtils26) |
| See the image and GStreamer libraries working together | [DeepStreamExamples](https://github.com/excubiteur/DeepStreamExamples) |
| Turn C++ values into text and back, without registration code | [StringConverter26](https://github.com/excubiteur/StringConverter26) |
| Enumerate, get and set class members by name | [Bourgeoisie26](https://github.com/excubiteur/Bourgeoisie26) |
| Load an object from a `name = value;` config | [PropertyInitDemo](https://github.com/excubiteur/PropertyInitDemo) |
| Write AMPL-style optimisation models in C++ | [SafeArray26](https://github.com/excubiteur/SafeArray26) |
| Reuse the metaprogramming building blocks | [MetaUtils26](https://github.com/excubiteur/MetaUtils26) |
| See AMPL-style modelling in Lean 4 | [Lean4AMPL](https://github.com/excubiteur/Lean4AMPL) |
| Write business rules that run and can be proved | [Lean4BRMS](https://github.com/excubiteur/Lean4BRMS) |

## How the C++ libraries fit together

An arrow means "is used by".

```mermaid
graph LR
    Meta[MetaUtils26] --> Str[StringConverter26]
    Meta --> Bour[Bourgeoisie26]
    Meta --> Safe[SafeArray26]
    Meta --> Img[ImageUtils26]
    Meta --> Gst[GstUtils26]
    Bour --> Gst
    Str --> Prop([PropertyInitDemo])
    Bour --> Prop
    Meta --> DS([DeepStreamExamples])
    Bour --> DS
    Img --> DS
    Gst --> DS
```

Rectangles are libraries and rounded boxes are examples. The Lean 4 repositories stand apart from this graph.

A good reading order is MetaUtils26, then whichever branch interests you:

- **Properties and text:** Bourgeoisie26 → StringConverter26 → PropertyInitDemo
- **Vision and video:** ImageUtils26 → GstUtils26 → DeepStreamExamples
- **Optimisation:** SafeArray26 → Lean4AMPL
- **Rules and proofs:** Lean4AMPL → Lean4BRMS

## The libraries

### MetaUtils26: the foundation

`TypeList`, `ExpectedTuple`, `OptionalTuple`, `FixedString` and reflection helpers.

- `ExpectedTuple` collects several `std::expected` results and stops at the first failure. This is handy for allocating a series of GPU buffers.
- `TypeList` is what [Bourgeoisie26](https://github.com/excubiteur/Bourgeoisie26) returns when you ask for a class's properties, so you can filter and iterate over them at compile time.

Start with [`TypeListTutorial`](https://github.com/excubiteur/MetaUtils26/tree/HEAD/examples).

### StringConverter26: values ↔ text

Plain aggregates, enums, containers, variants, optionals, tuples and recursive types are converted with no registration, because reflection supplies the names and types. When you want your own notation, such as `rgb(255, 0, 0)` or `250ms`, specialise `CustomConverter<T>`. Parse errors carry an offset, and a successful parse gives a tree you can inspect.

Start with [`StringConverter26Tutorial`](https://github.com/excubiteur/StringConverter26/tree/HEAD/examples), which is written to be read from top to bottom.

### Bourgeoisie26: propertied classes

Annotate members, then use `Properties<T>` to enumerate, read and write them:

```cpp
struct Person {
  [[= GetterSetter<"Age">]]    int age;
  [[= Getter<"Score">]]        int score;
  int height;                  // not annotated, so not a property
  [[= SetterOnly<"Weight">]]   float weight;
};
```

Functions and private data members can be properties too.

Start with [`PropertiesTutorial`](https://github.com/excubiteur/Bourgeoisie26/tree/HEAD/examples).

### ImageUtils26: NPP and IPP parameters as real parameters

**Why it exists.** NVIDIA NPP and Intel IPP encode parameters in function names. `nppiDistanceTransformPBA_8u16u_C1R_Ctx` says: 8-bit unsigned input, 16-bit unsigned output, one channel, region of interest, explicit stream context. Changing a pixel type means finding and typing a different function name, and nothing in generic code can do that for you.

ImageUtils26 turns those encoded details back into ordinary C++ parameters and puts the compiler to work:

1. **Buffers know what they hold.** Data type, channel count, width, height and stride can be fixed at compile time or left to run time.
2. **Values are strongly typed.** `W{313}` and `H{317}` cannot be mistaken for one another.
3. **The library finds the vendor function.** It builds the name from the buffer types at compile time and uses reflection to look it up.

So you write one call, and the buffer types choose the variant:

```cpp
using namespace NvUtils26::Abbreviated;
using Image = ImageProperties<C1, W{313}, H{317}>;

// ... allocate src (Npp8u), truncated (Npp16u), exact (Npp32f), scratch ...

NvUtils26::DistanceTransformPBA(src, site, site, std::nullopt, std::nullopt,
                                std::nullopt, truncated, scratch, ctx);  // ..._8u16u_C1R_Ctx
NvUtils26::DistanceTransformPBA(src, site, site, std::nullopt, std::nullopt,
                                std::nullopt, exact, scratch, ctx);      // ..._8u32f_C1R_Ctx
```

Errors come back as `std::expected` rather than as status codes you might forget to check.

| Target | Back end | Needs |
|---|---|---|
| `ImageUtils26::ImageUtils26` | Shared image types, geometry and buffers | MetaUtils26 only |
| `ImageUtils26::NvUtils26` | NVIDIA GPU | CUDA toolkit with NPP |
| `ImageUtils26::IppUtils26` | x86 CPU | Intel IPP |
| `ImageUtils26::ArmUtils26` | Arm CPU | NEON (aarch64) |

Where to look:

- [`examples/`](https://github.com/excubiteur/ImageUtils26/tree/HEAD/examples): the same distance transform with [NPP](https://github.com/excubiteur/ImageUtils26/blob/HEAD/examples/NPPDistanceTransform.cpp) (a C++26 version of [NVIDIA's sample](https://github.com/NVIDIA/CUDALibrarySamples/blob/master/NPP/distanceTransform/distanceTransform.cpp)) and with [IPP](https://github.com/excubiteur/ImageUtils26/blob/HEAD/examples/IPPDistanceTransform.cpp). Reading them side by side shows what the two back ends share.
- [`NvUtils26/Reflect.cppm`](https://github.com/excubiteur/ImageUtils26/blob/HEAD/src/NvUtils26/Reflect.cppm): how function names are built.
- [`IppUtils26/Ippi.cppm`](https://github.com/excubiteur/ImageUtils26/blob/HEAD/src/IppUtils26/Ippi.cppm): how a function is looked up across a module boundary.

The example input images are not in the repository. Supply your own raw 8-bit grey files in `../images/` with the names and sizes the examples expect.

### GstUtils26: GStreamer elements from annotated classes

Write a transform element as a C++ class. Its properties, caps and description are declared with types and annotations, and the library handles the GObject boilerplate.

```cpp
[[= GetterSetter<"something",
                 NumericPropDesc{Nick{"SomeNick"}, Blurb{"SomeBlurb"}, 0, 100, 0}>]]
int m_something;
```

Start with [`GstPluginExample.cpp`](https://github.com/excubiteur/GstUtils26/blob/HEAD/examples/GstPluginExample.cpp). [`GstPluginTest.cpp`](https://github.com/excubiteur/GstUtils26/blob/HEAD/examples/GstPluginTest.cpp) exercises every property kind through the GObject API.

### SafeArray26: type-safe optimisation modelling

AMPL-inspired sets, parameters, variables and constraints, solved with [HiGHS](https://highs.dev/) or [SCIP](https://www.scipopt.org/). Indexing is type-checked: a variable indexed by `STOCKS` cannot be indexed by a week. The compiler also checks objective curvature, so a convex cost can be subtracted from a profit you maximise but never added to it.

```cpp
using PROD  = Set<"PROD">;
using WEEKS = Set<"WEEKS">;
using steel = Model<"steelpl2">;
using Make  = Var<steel, "Make", double, PROD, WEEKS>;
```

Start with [`examples/AMPL`](https://github.com/excubiteur/SafeArray26/tree/HEAD/examples/AMPL): five models from the AMPL book, each solved with both back ends.

## Cross-library examples

### PropertyInitDemo

[This demo](https://github.com/excubiteur/PropertyInitDemo) combines two libraries. Bourgeoisie26 says which properties exist, and StringConverter26 parses each value into the property's type. The result is a generic `load()` and `save()` for any annotated class:

```text
prop1 = true;
palette = rgb(255, 0, 0), rgb(0, 128, 255);
timeout = 3s;
workers = 16;
```

It also shows range checks, all-or-nothing loading, errors with line and column, and finding what is under a cursor.

### DeepStreamExamples

[This repository](https://github.com/excubiteur/DeepStreamExamples) holds NVIDIA's `gst-dsexample` plugin, rewritten on ImageUtils26 and GstUtils26. It adds two modules: `NvUtils26.Surface` (`NvBufSurface` wrappers and ROI preprocessing) and `NvUtils26.DeepStream` (metadata helpers). It needs the DeepStream SDK.

## Lean 4

### Lean4AMPL: optimisation models

[Lean4AMPL](https://github.com/excubiteur/Lean4AMPL) asks what AMPL looks like embedded in Lean 4. A `model ... where` block reads much like AMPL, data comes from `.dat` files, and HiGHS does the solving. It covers the same five book models as SafeArray26, so you can compare the two approaches.

```sh
lake build
lake exe transp3    # also multmip1 multmip3 steelpl2 sched
```

### Lean4BRMS: business rules

[Lean4BRMS](https://github.com/excubiteur/Lean4BRMS) asks what happens when a binding rule is written once, as definitions that run and can be proved. The first rule set is [Appendix 7A of the Singapore Electricity Market Rules](https://www.home.emcsg.com/-/media/Market-Administration/Market-Rules/Yr2023-Yr2026/01Jan2026/Clean/Appendix-7A-Calculation-of-Reserve-Responsibility-Shares-1Jan26.pdf?rev=5800e391a03c4e1387b5d9444ffece2a&hash=DE35C847DAD678E652351408BDA2FFC2), which allocates the cost of reserve among generators.

The rules are written in an AMPL-like language, with units and currency checked by the compiler:

```
set PrimaryContingencyUnits alias PCU := {g in GRF diff SCU : SZ[g] > CSZ};
set TierSizes alias TIER ordered := setof {g in PCU} SZ[g];
```

The theorems are proved about the rules themselves: the shares sum to 1 and the charges recover the reserve cost, for any data meeting the rules’ stated requirements. A second study writes out a 2023 Western Australian exposure draft, with no claim about the actual market rules. This is a study, not an official text.

```sh
lake build
lake exe CalculateShares Data/Example.csv
```

## Building the C++ libraries

**You need:** GCC 16.2 (for `-freflection` and `import std`), CMake 4.5+, Ninja and Conan 2. The provided profile expects GCC in `/opt/gcc-16.2.0`; edit `conan/profiles/gcc16` if yours is elsewhere.

The packages are not fetched from a remote, so create them in your local Conan cache in dependency order. To build the libraries that need no vendor SDK:

```sh
conan profile detect --exist-ok
for repo in MetaUtils26 StringConverter26 Bourgeoisie26 SafeArray26; do
  git clone https://github.com/excubiteur/$repo
  (cd $repo && conan create . -pr conan/profiles/gcc16 --build=missing)
done
```

Then add what you need:

| Repository | Create first | Also needs |
|---|---|---|
| ImageUtils26 | MetaUtils26 | CUDA with NPP, Intel IPP (each can be switched off) |
| GstUtils26 | MetaUtils26, Bourgeoisie26 | GStreamer 1.0 development packages, pkg-config |
| PropertyInitDemo | MetaUtils26, StringConverter26, Bourgeoisie26 | |
| DeepStreamExamples | MetaUtils26, Bourgeoisie26, ImageUtils26, GstUtils26 | DeepStream SDK, CUDA with NPP, GStreamer, Intel IPP on x86 |

PropertyInitDemo and DeepStreamExamples are applications, so use `conan build` rather than `conan create` for them.

To build ImageUtils26 without the vendor libraries:

```sh
conan create . -pr conan/profiles/gcc16 --build=missing \
  -o "&:with_cuda=False" -o "&:with_ipp=False"
```

## History

The libraries started life together in [CppUtils26](https://github.com/excubiteur/CppUtils26) and were then split into separate repositories.
