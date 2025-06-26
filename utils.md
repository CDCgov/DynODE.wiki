# `dynode.utils` Submodule

The `dynode.utils` submodule provides a collection of utility functions and classes that support the core functionality of the DynODE framework. These utilities are used throughout the `config`, `infer`, `simulation`, and `typing` submodules to facilitate tasks such as logging, data manipulation, datetime conversions, and visualization.

## Overview

The `utils` submodule is organized into several files, each targeting a specific set of helper functions:

- **`custom_log_formatter.py`**: Defines custom formatting for log messages.
- **`datetime_utils.py`**: Provides functions for converting between simulation days, dates, and epidemiological weeks.
- **`log.py`**: Contains the main logging setup and configuration functions.
- **`log_decorator.py`**: Implements a decorator for logging function calls and execution times.
- **`splines.py`**: Contains utilities for working with cubic splines, used in parameter interpolation.
- **`utils.py`**: General-purpose helper functions for data manipulation and parameter handling.
- **`vis_utils.py`**: Outdated but still available visualization utilities for plotting model outputs.

These utilities are imported and used by other submodules, such as `config` (for parameter and date handling), `infer` (for logging and checkpointing), and `simulation` (for plotting and analysis).

## Key Functionalities

### Datetime Utilities

The `datetime_utils.py` module provides functions to convert between simulation days and real-world dates, as well as to epidemiological weeks. These are essential for aligning simulation outputs with observed data and for reporting.

- `sim_day_to_date(sim_day, init_date)`
- `sim_day_to_epiweek(sim_day, init_date)`
- `date_to_sim_day(date, init_date)`
- `date_to_epi_week(date)`


### Data Manipulation and Parameter Utilities

The `utils.py` file includes functions for:

- Flattening nested parameter lists.
- Dropping dictionary keys by substring.
- Identifying indexes of parameters that are distributions.
- Vectorizing objects for efficient computation.


### Visualization

The `vis_utils.py` module provides plotting functions, such as `plot_model_overview_subplot_matplotlib`, for visualizing simulation results. While marked as outdated, these functions are still available for generating quick plots of model outputs.

## Logging
please see the [logging documentation](./Logging.md) for details on how to use the logging utilities in DynODE.

