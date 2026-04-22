# Instructions

## Installation

- Make sure to install a debug version and a release version (you can have two different build directories, or just use 2 different top-level directories if you want)
  - The debug version runs slower, but allows you to debug (it has more details when you run into errors)
  - The release version is _significantly_ faster but does not print in as much detail when you segfault

## Flow

1. Generate `.fir` in Chipyard (`sims/verilator` -> `make debug CONFIG=<config>`
2. Delete annotations (inside `%[[` to the corresponding closing brackets `]]`)
3. Add the following to the `.fir` annotations (with a comma between each JSON, kind of like a list, but with no trailing comma):
  - `{"class": "sifive.enterprise.firrtl.ConvertMemToRegOfVecAnnotation$"}`
  - `{"class": "circt.HHoudiniSplitMemsAnnotation"}`
3. Change the module from `TestHarness` to what you want to look at (`Core` for `Sodor1StageConfig`)
4. Remove all the `printf` statements -- you can do this with the following command: `sed -i '$!N;/\n[[:space:]]*printf/d;P;D' <file.fir>`
5. Run `firtool --btor2 <file.fir>` to turn your file from a `.fir` file to a `.btor2` file

## How to debug each pass of CIRCT

`firtool Sodor1.fir --btor2 -o output.btor2 -mlir-print-ir-after="convert-hw-to-btor2"` is an example of what you can do

--

## Where things are

- The place to make it not flatten: `lib/Firtool/Firtool/cpp:441`
  - When you do this, try and output MLIR versions (try and get the one after each pass)
- The place to handle modules: `lib/Conversion/HWToBTOR2/HWToBTOR2.cpp:runOnOperation` (end of file)
  - You want something that walks over modules, and then for each individual

```
Log executions of toplevel module passes

intDebugInfo, disallowExpressionInliningInPorts, disallowMuxInlining, emitWireInPort, emitBindComments, omitVersionComment, caseInsensitiveKeywords
  --output-final-mlir=<filename>                             - Optional file name to output the final MLIR into, in addition to the output requested by -o
  --output-hw-mlir=<filename>                                - Optional file name to output the HW IR into, in addition to the output requested by -o
```


### How things connect to each other

- Look at another circt pass (maybe HW to SMT for example, or just an easier one)
- For how they go over modules

### General thoughts for how to edit this

#### Steps

- Remove the flatten modules pass
- Generate separate files for each module (?)


## HHoudini FIRRTL Annotations

The HHoudini modular BTOR2++ flow is enabled by emitting BTOR2++:

```
$ firtool design.fir --format=fir --btor2pp -o design.btor2pp
```

The following circuit-level annotations control which repeated state structures
are preserved as wrapper and row modules for downstream memoization:

```
circuit Top: %[[
  {"class": "circt.HHoudiniSplitMemsAnnotation"}
]]
```

`circt.HHoudiniSplitMemsAnnotation` splits supported FIRRTL memories directly
into wrapper and row modules. This keeps memories as memory-shaped structures in
the HHoudini modular output.

```
circuit Top: %[[
  {"class": "circt.HHoudiniSplitRegVecsAnnotation"}
]]
```

`circt.HHoudiniSplitRegVecsAnnotation` splits only multi-element top-level
`Reg(Vec(...))` and `RegInit(Vec(...))` values into wrapper and row modules.
Scalar registers, bundle registers, and one-element vectors are left on the
normal flattening path. This annotation does not convert memories.

To convert memories to `Reg(Vec(...))` first and then split the resulting vector
registers, use the existing mem-to-reg annotation together with the HHoudini
reg-vec annotation:

```
circuit Top: %[[
  {"class": "sifive.enterprise.firrtl.ConvertMemToRegOfVecAnnotation$"},
  {"class": "circt.HHoudiniSplitRegVecsAnnotation"}
]]
```

In the BTOR2++ firtool pipeline, memory conversion runs before reg-vec
splitting, so the produced vector register wrappers appear in the modular
BTOR2++ and HW IR. `circt.HHoudiniSplitRegVecsAnnotation` by itself leaves
`firrtl.mem` operations alone.

The flat BTOR2 flow still accepts
`sifive.enterprise.firrtl.ConvertMemToRegOfVecAnnotation$` and runs the
mem-to-reg conversion as part of the normal FIRRTL lowering pipeline. The
HHoudini split-mem and split-reg-vec annotations are intended for modular
BTOR2++ output; flat BTOR2 lowering ultimately flattens the state structure.
