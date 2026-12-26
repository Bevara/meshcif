# meshcif
This filter reads the crystals, molecules and proteins of CIF and passes them on to mesh3d, which draws them as a picture or as an interactive scene.

Name both filters: `with="meshcif_1;mesh3d_1"`. The model goes from one to the other as it is
in memory, without a file format between them; see
[mesh3d](https://github.com/Bevara/mesh3d) for how it is drawn.

| Read | Not read |
|---|---|
| crystals: symmetry operations, atoms in several places (the first is drawn), molecules made whole, edges of the cell; proteins and nucleic acids: a tube per chain, ligands; components of the Protein Data Bank | a crystal with a space group and no symmetry operations, magnetic and modulated structures, helices and sheets as ribbons, water of proteins |

Two atoms are bonded when they are as close as their covalent radii allow: the bonds
that the file may list are not read. A salt, a metal or a framework is cut at the unit
cell.

## Requirements

[CMake](https://cmake.org/) is used as a build system. To install it, follow
[Debian build instructions](developing_in_debian.md).

[Emscripten SDK](https://emscripten.org/) is required for building
WebAssembly artifacts. To install it, follow the
[Download and Install](https://emscripten.org/docs/getting_started/downloads.html)
guide:

```bash
cd $OPT

# Get the emsdk repo.
git clone https://github.com/emscripten-core/emsdk.git

# Enter that directory.
cd emsdk

# Download and install the latest SDK tools.
./emsdk install latest

# Make the "latest" SDK "active" for the current user. (writes ~/.emscripten file)
./emsdk activate latest
```

## Building the accessor

```bash
# Setup EMSDK and other environment variables. In practice EMSDK is set to be
# $OPT/emsdk.
source $OPT/emsdk/emsdk_env.sh

# Assuming you are in the root level of the cloned repo :
emcmake cmake .
emmake make
```

Once built, you can use and distribute meshcif_1.wasm with your universal tags.

## Documentation

For more details, please visit our documentation at https://bevara.com/documentation/develop/.
