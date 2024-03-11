Unlike Vaccination and External Infectious individuals, artificially modifying beta does not always have to be in the form of a continuously differentiable functions. In order to model policy changes or other external factors that may influence transmission, the Scenarios Mechanistic Model contains support for external Beta coefficients. Beta coefficients can follow a continuous distribution, such as a sine wave to model seasons, or can be a piecewise function to model closure of businesses or other policy changes.  

Users may specify points in time where the beta coefficient may suddenly change through the `BETA_TIMES` and `BETA_COEFICIENTS` parallel lists in the configuration scripts. At each time point specified in `BETA_TIMES`, the corresponding `BETA_COEFICIENT` is multiplied with beta up until the next `BETA_TIME` is reached.  

Users may also specify a continuous distribution of their choice by overriding the `beta_coef()` function within the Mechanistic Model itself. 

All that really matters is that the function itself is jax just-in-time compatible. 