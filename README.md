# CoolPropWrapper

A MATLAB interface to [CoolProp](https://coolprop.org/) for calculating thermodynamic and transport properties of fluids.

`CoolPropWrapper` provides an object-oriented MATLAB interface around CoolProp's `AbstractState` API. It is designed to make CoolProp property calculations convenient from MATLAB while retaining access to CoolProp's different backends, phase information, saturation properties, and transport properties.

**NOTE:** The `CoolPropWrapper` is currently designed to not be used in a namespace folder (i.e. `+CoolPropWrapper`). When used in a namespace folder, as the case in [OpenSTREAM](https://github.com/OpenSTREAM-solvers/openstream), the utility functions in the `convertUnits` sub-namespace do not work due to the lack of a fully qualified namespace. This does not affect the functionality of the CoolPropWrapper class itself. A workaround for this issue is being investigated.

## Features

* MATLAB interface to CoolProp's `AbstractState`
* Support for multiple CoolProp backends:

  * `HEOS`
  * `TTSE&HEOS`
  * `BICUBIC&HEOS`
* Fluid configuration through a simple MATLAB interface
* Thermodynamic properties including:

  * Pressure
  * Temperature
  * Density
  * Specific enthalpy
  * Specific entropy
  * Internal energy
  * Specific heats
  * Speed of sound
* Transport properties including:

  * Dynamic viscosity
  * Thermal conductivity
* Phase identification
* Saturation properties
* Vapor/liquid quality
* MATLAB-oriented scalar, matrix, and vector evaluation
* Serialization support for saving and restoring wrapper state

## Requirements

### MATLAB

A recent MATLAB release with Python integration is required.

The Python environment used by MATLAB must be compatible with the MATLAB release. For example:

| MATLAB | Python       |
| ------ | ------------ |
| R2024b | 3.9  to 3.12 |
| R2025b | 3.9  to 3.12 |
| R2026b | 3.10 to 3.14 |

Other supported MATLAB/Python combinations may also work, subject to MATLAB's Python compatibility requirements. For more details, see [Mathworks.com](https://www.mathworks.com/support/requirements/python-compatibility.html).

### Python

The wrapper requires:

* [CoolProp](https://pypi.org/project/CoolProp/)
* [nanobind](https://pypi.org/project/nanobind/) - `nanobind` is sometimes missing in barebones installations of Python.

The Python dependencies are listed in:

```text
requirements.txt
```

Install them with:

```bash
python -m pip install -r requirements.txt
```

The Python interpreter used by MATLAB must be the same environment in which these packages are installed.

You can check the interpreter MATLAB is using with:

```matlab
pyenv
```

and configure it with:

```matlab
pyenv("Version", "/path/to/python")
```

The exact Python executable should be selected according to the MATLAB release being used.

## Installation

Clone the repository:

```bash
git clone https://github.com/mfval/CoolPropWrapper.git
```

Add the repository to the MATLAB path:

```matlab
addpath(genpath("/path/to/CoolPropWrapper"))
```

Install the Python dependencies:

```bash
python -m pip install -r requirements.txt
```

Then configure MATLAB to use that Python installation:

```matlab
pyenv("Version", "/path/to/python")
```

Verify that CoolProp is available:

```matlab
py.importlib.import_module("CoolProp")
```

## Basic Usage

Create a wrapper using the default configuration:

```matlab
fluid = CoolPropWrapper();
```

The default configuration is:

* Fluid: `Water`
* Backend: `TTSE&HEOS`
* Output mode: `mat`

A different fluid can be selected when constructing the object:

```matlab
fluid = CoolPropWrapper("R245fa");
```

The fluid and backend can also be changed after construction:

```matlab
fluid.setFluid("Water");
fluid.setAbstractStateSrc("HEOS");
```

## Thermodynamic Properties

Properties can be evaluated from two independent thermodynamic state variables.

For example, calculate the density of water from temperature and pressure:

```matlab
rho = fluid.density("T", 300, "P", 101325);
```

Similarly:

```matlab
h = fluid.enthalpy("T", 300, "P", 101325);   % Enthalpy
s = fluid.entropy("T", 300, "P", 101325);    % Entropy
cp = fluid.cp("T", 300, "P", 101325);        % Specific heat capacity at constant pressure
cv = fluid.cv("T", 300, "P", 101325);        % Specific heat capacity at constant volume
```

The wrapper uses the same general input convention throughout the property interface:

```text
property(Atype, A, Btype, B)
```

where `Atype` and `Btype` identify the two independent state variables.

For example:

```matlab
fluid.density("T", 300, "P", 101325)
```

means:

```text
Density(Temperature = 300 K, Pressure = 101325 Pa)
```

The underlying CoolProp input-pair selection is handled automatically by the wrapper.

## Vector and Matrix Calculations

The wrapper supports MATLAB-oriented evaluation modes.

In the default `mat` mode, inputs can be combined using MATLAB's array semantics:

```matlab
T = 300:10:500;
P = 101325;

rho = fluid.density("T", T, "P", P);
```

, which results in:

```matlab
rho - 
     996.5569
     993.3836
     ...
       0.4696
       0.4596
       0.4501
       0.4409
```

Scalar inputs are expanded to match array inputs. If both inputs were vectors:

```matlab
T = [300 350 400];
P = [1e5 2e5 3e5];

rho = fluid.density("T", T, "P", P);
```
, then:

```matlab
rho =

  996.5563  996.6012  996.6461
  973.7279  973.7725  973.8170
    0.5476    1.1081  937.5139
```

The output mode can be changed with:

```matlab
fluid.setOutputMode("mat");
```

or:

```matlab
fluid.setOutputMode("vec");
```

The `vec` mode provides paired vector evaluation:

```matlab
fluid.setOutputMode("vec");

T = [300 350 400];
P = [1e5 2e5 3e5];

rho = fluid.density("T", T, "P", P);
```

, then:

```matlab
rho =

  996.5563
  973.7725
  937.5139
```


## Phase Properties

The wrapper provides methods for determining the thermodynamic phase of the current state.

For example:

```matlab
phase = fluid.phase("T", 300, "P", 101325);
```

Phase-related functionality is exposed through the same state-variable interface used by the other property methods.

## Saturation Properties

Saturation properties can be evaluated using the appropriate independent variable and vapor/liquid quality.

For example, a saturated state can be specified using temperature and quality:

```matlab
h = fluid.enthalpy("T", 373.15, "Q", 0);
```

for saturated liquid, while:

```matlab
h = fluid.enthalpy("T", 373.15, "Q", 1);
```

represents saturated vapor.

Quality can also be calculated from a thermodynamic state when supported by CoolProp.

## Transport Properties

Transport properties are available through the same interface.

For example:

```matlab
mu = fluid.viscosity("T", 300, "P", 101325);
k  = fluid.conductivity("T", 300, "P", 101325);
```

where:

* `viscosity` returns dynamic viscosity
* `conductivity` returns thermal conductivity

## Changing the CoolProp Backend

The CoolProp backend can be selected using:

```matlab
fluid.setAbstractStateSrc("HEOS");
```

Available backends include:

```text
HEOS
TTSE&HEOS
BICUBIC&HEOS
```

For example:

```matlab
fluid.setAbstractStateSrc("HEOS");
fluid.setFluid("Water");
```

The backend selection is passed through to the underlying CoolProp `AbstractState`.

## API

### Configuration

| Method                | Description                         |
| --------------------- | ----------------------------------- |
| `CoolPropWrapper`     | Construct a CoolProp wrapper        |
| `setFluid`            | Change the working fluid            |
| `setAbstractStateSrc` | Change the CoolProp backend         |
| `setOutputMode`       | Select MATLAB array evaluation mode |

### Thermodynamic Properties

The wrapper exposes MATLAB methods corresponding to commonly used CoolProp properties, including:

| Method           | Description                          |
| -------------    | ------------------------------------ |
| `temperature`    | Temperature                          |
| `pressure`       | Pressure                             |
| `density`        | Mass density                         |
| `enthalpy`       | Specific enthalpy                    |
| `entropy`        | Specific entropy                     |
| `cp`             | Specific heat at constant pressure   |
| `cv`             | Specific heat at constant volume     |
| `viscosity`      | Dynamic viscosity                    |
| `conductivity`   | Thermal conductivity                 |
| `prandtl`        | Prandtl number                       |
| `surfaceTension` | Surface tension                      |
| `phase`          | Thermodynamic phase                  |
| `quality`        | Vapor quality                        |
| `TsatP`          | Saturation temperature from pressure |
| `PsatT`          | Saturation pressure from temperature |

Additional thermodynamic properties exposed by the class follow the same calling convention:

```matlab
property(Atype, A, Btype, B)
```

## Supported Input Pairs

The wrapper converts MATLAB state-variable names into the corresponding CoolProp input pairs. 

Common state variables include:

| Variable | Description      |
| -------- | ---------------- |
|`t`, `T`  | Temperature      |
|`p`, `O`  | Pressure         |
|`q`, `Q`  | Quality          |
|`d`, `D`  | Density          |
|`h`, `H`  | Enthalpy         |
|`s`, `S`  | Entropy          |
|`u`, `U`  | Internal energy  |

The supported combinations are handled internally by `generateUpdatePair`, allowing the public property methods to use a consistent interface regardless of the underlying CoolProp input-pair representation.

## Error Handling

Errors originating from CoolProp are propagated through the MATLAB/Python interface.

When diagnosing a property calculation, it can therefore be useful to first verify that the requested state is valid for the selected CoolProp backend and fluid.

For example:

```matlab
fluid = CoolPropWrapper();
fluid.setFluid("Water");

phase = fluid.phase("T", 373.124, "P", 101325);
```

results in an error:

```text
   Error using AbstractState>CoolProp.CoolProp.AbstractState.update
   Python Error: ValueError: Saturation pressure [101325 Pa] corresponding to T [373.124 K] is within
   1e-4 % of given p [101325 Pa]

   Error in AbstractState>CoolProp.CoolProp.AbstractState.update (line 106)

   Error in CoolPropWrapper.CoolPropWrapper/phase (line 529)
               phase = obj.property(Atype,A,Btype,B,{'ph'});
```

If the calculation fails, check:

1. The MATLAB Python environment with `pyenv`
2. That CoolProp is installed in that environment
3. The selected fluid name
4. The selected backend
5. That the supplied state variables define a valid thermodynamic state allowed by CoolProp

## License

See [`LICENSE`](LICENSE) for licensing information.

## Acknowledgements

This project uses [CoolProp](https://coolprop.org/), an open-source thermophysical property library.

Please refer to the CoolProp project for documentation of the underlying thermodynamic models, property definitions, and supported fluids.

## Related Projects

* [CoolProp](https://coolprop.org/) — Thermophysical property library
