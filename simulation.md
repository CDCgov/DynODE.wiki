# DynODE `simulation` Module

The `simulation` module provides utilities for solving systems of ordinary differential equations (ODEs) using the [diffrax](https://docs.kidger.site/diffrax/) library. This module is designed to support compartmental models, such as those used in epidemiology, by integrating ODEs over a specified time period and saving the results at configurable intervals.

## `simulate` Function

```python
simulate(
    ode: ODE_Eqns,
    duration_days: int,
    initial_state: CompartmentState,
    ode_parameters: AbstractODEParams,
    solver_parameters: SolverParams,
    sub_save_indices: Optional[Tuple[int, ...]] = None,
    save_step: int = 1,
) -> Solution
```

### Purpose

The `simulate` function numerically solves a user-supplied ODE system over a given number of days, returning a `diffrax.Solution` object containing the compartment states at each saved time point.

### Key Features

- **ODE Solver:** Uses the [diffrax](https://docs.kidger.site/diffrax/) library for efficient and flexible ODE integration.
- **Custom ODEs:** Users must supply an ODE function (`ode`) with the following signature:
  ```python
  def ode(t: float, y: CompartmentState, params: AbstractODEParams) -> CompartmentGradients
  ```
  - `t`: Current time (float)
  - `y`: Current compartment state (tuple of JAX arrays)
  - `params`: Parameters object (must be a subclass of `AbstractODEParams`)
- **Flexible Saving:** 
  - `save_step` controls the interval at which states are saved (e.g., daily, weekly).
  - `sub_save_indices` allows saving only selected compartments.
- **Step Size Control:** Supports both constant and adaptive step size integration, configurable via `solver_parameters`.

### Parameters

- `ode`: Callable ODE function as described above.
- `duration_days`: Number of days to simulate.
- `initial_state`: Tuple of JAX arrays representing the initial state of each compartment.
- `ode_parameters`: Parameters object for the ODE, must match the expected type for the supplied ODE function.
- `solver_parameters`: a `SolverParams` object containing solver configuration, such as step size and error tolerances.
- `sub_save_indices`: Optional tuple of indices specifying which compartments to save.
- `save_step`: Interval (in days) at which to save the solution.

### Returns

- `diffrax.Solution`: Contains the time points and compartment states for the simulation.

### Example

```python
solution = simulate(
    ode=my_ode_function,
    duration_days=100,
    initial_state=initial_state_tuple,
    ode_parameters=my_params,
    solver_parameters=my_solver_params,
    sub_save_indices=(0, 2),  # Save only compartments 0 and 2
    save_step=7,              # Save weekly
)
```

### Notes

- All compartment states must be JAX arrays.
- The ODE function must accept parameters in the order: `(t, y, params)`.
- For more details on the `diffrax` solution object, see the [diffrax Solution documentation](https://docs.kidger.site/diffrax/api/solution/).
