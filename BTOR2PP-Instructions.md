# BTOR2pp Instructions

## Extensions

* `<lid>` refers to the line ID (for each individual module)
* `include <file> <module1> ...`
    * Says what dependencies are needed for this module to work
    * For example, if a module C has `inst A` in it, then the same file will also have `include A` at the start of the file
    * Probably no need to add an `<lid>` for this
    * do filepath, not module name
    * Includes are just 1 file deep (i.e. they don’t include recursively – other inner modules should do this)
* `module <name> { ... }`
    * Each module will have its own btor2 instructions (for example: `sort`, `input`, `output`, etc.
    * Each module’s `<lid>` will start at 1
    * Whenever you have a new module in your code, the `module` instruction can be used to encapsulate the logic for that individual module
    * Each module will be in its own file
* `<lid> ref <module_name> <lid_in_external_module>`
    * `ref` references an instruction from another module
    * Specifically, `ref` will likely reference an `input` of a module 
    * `ref` can also be used to reference an `output` of a module too (for example, if you have module `A` inside module `C`, then it is likely that `ref` will be used to connect the inputs and outputs
    * `ref` should not stand on its own – it should instead be used in conjunction with `set`
    * Should only be `input` or `output`
* `<lid> inst <module_name>`
    * `inst` creates an instance of a module
    * If you have a module `A` inside module `C`, then inside `module C`, you would write `inst A` to instantiate `A`.
* `<lid> set <instance_lid> <ref_lid> <local_lid>`
    * Set can only be used for inputs (If you have module `A`, and inside module `A`, and instantiation of `B` that takes an input from `A`), you would use set
    * `set` sets a referenced line in an instantiated module to the value at `<local_lid>`
    * `instance_lid` refers to the `lid` containing the instance that you want to refer to
    * `ref_lid` refers to the `lid` that contains the reference to the other module
    * `local_lid` refers to an `lid` in the current module, and basically says that you’re connecting together what the `ref` is connecting to with what your `local_lid` is connecting to
    * You need to make sure that the connection direction makes sense here
    * `local_lid` can refer to any line (doesn’t need to be an input to output)
* `<lid> get <instance_lid> <ref_id>`
    * `<ref_id>` must connect to an output and refers to the lid that contains the reference to the other module
* Generally speaking, you’ll see `set` and `ref` used in conjunction (while `inst` will be used alone, usually)
