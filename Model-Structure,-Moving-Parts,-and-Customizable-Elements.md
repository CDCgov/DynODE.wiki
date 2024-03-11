# Model Structure 

This model is a derivation of what some may call an SEIS compartmental model, where individuals begin and end as susceptible (or possibly dead). However, individuals are not considered fully susceptible to any virus unless they have no previous immunological exposure to it. Individuals with previous exposure, whether through vaccination or infection, are considered partially susceptible. As described later the model itself stores all individuals together, fully susceptible is a subset of the partially susceptible compartment. 

Note: for some examples, this text may refer to how individuals would move through components of the model. This is an ordinary differential equation (ODE) model, so an “individual” does not have the same definitions as in something like an agent-based model. These example individuals are just for ease of understanding and don’t imply there are individuals in the model in implementation. 

## Compartments: 

The basic mechanistic model is a modified SEIR model with additional stratifications and partial immunity following infection.  There are 3 different infection state compartments, and one bookkeeping compartment:  

Susceptible: people who are not infected. This subpopulation may have varied levels of immunity, depending on infection and vaccination history.  For convenience in code, we include both fully and partially susceptible individuals in this compartment, although some models would instead place previously infected individuals in a recovered or partially immune compartment.  This distinction is purely sematic. 

Exposed: people who are infected but not yet infectious. Note that all exposed people will eventually become infectious; this is distinct from the other common usage of “exposed” in public health (to have interacted with an infectious person, irrespective of whether transmission occurred). 

Infectious: people who are infected and infectious. Our model does not at present consider varying levels of severity or behavioral responses to infection (e.g., staying home while sick, seeking hospital care). 

Cumulative: a bookkeeping compartment which tracks the number of individuals who move from the susceptible to exposed compartments, i.e., the cumulative incidence of new infections. 

## Immunity 

Immunity in the model is defined by the combination of immunogenic events (infections and vaccinations) a subpopulation has experienced, and the time since the most recent immunogenic event.  The ordering of these events, and the timing of events before the most recent one, do not affect the level of protection.  In addition to the passing of time, immunity to a particular challenging pathogen strain may be reduced.  For example, people who have been infected with strain A may have a high level of protection against reinfection by A, but modest protection against B, and perhaps even lower protection against some strain C. 

In the current version of the model, only infection and vaccination can increase immunity.  In the future we may add support for non-infecting exposures that boost immunity in people who are primed by previous immunogenic events. 

## Compartment Strata 

Each of the 4 compartments is stratified in 4 different ways: 

Age bin: a user-defined age bin which is non-overlapping and has a minimum age of 0 years old, and a maximum age of 85+. All individuals older than 85 are functionally counted as 85 years old for calculations involving age. 

Immune History: An integer casted binary representation of the immune history of that individual. With 3 strains, there are 2^3 = 8 possible combinations (not permutations) of immune histories. The order that populations are infected with different viruses is not tracked (that would be permutations).  

In an example 2 strain model there would be the following immune history states. 

int(00) = 0: no previous infection with either strain 

int(01) = 1: A previous infection with strain 0. 

int(10) = 2: A previous infection with strain 1. 

int(11) = 3: a previous infection with both strain 0 and 1. 

The reason immune history is stored this way is so an infecting strain “A” may be represented by a sequence of zeros, with a 1 in the A'th index. Individuals exposed to A will be moved to the immune state corresponding to a bitwise OR between their immune state and “A”s representation.   

Vaccination History: an integer representing the number of vaccinations an individual has received. Maxing out at some value. Where further vaccinations do not increment the vaccination history strata 

Waning Compartment: (Susceptible Compartment Only): The index of a waning compartment a particular individual is in. Used to parameterize waning curves for the combined immunity of vaccination and previous infection. The number of waning compartments and the proportion of original immunity in each compartment is specified by the user at model initialization. 

Infected By Strain: (Exposed, Infectious, and Cumulative Compartments Only): The index of the strain that infected the population in that stratum. If a susceptible individual interacts with one infectious with strain 0, if that infection is successful, they will be moved to the exposed compartment, and their waning compartment index dimension will be replaced with the infected strain index dimension, with a value of 0.  

 

# Limitations: The Not-So-Easily Changed Bits 

## Compartments: SEIP*C 

The basic mechanistic model makes assumptions about the 4 basic compartments in the model, these assumptions are non-trivial to unravel and adding or removing a compartment would require rewiring transmission dynamics, but also initialization procedures and many of the configuration scripts. It is strongly suggested not to attempt to add or remove a compartment, and instead rewire transmission dynamics in a way to achieve desired results. 

In forward facing documentation of the model, you may see the P, or partially immune, compartment referenced as how we keep track of immunity in the model. When it comes to back-end implementation the P compartment does not exist, fully susceptible individuals are only a subset of individuals in the “S” compartment whose immune state is 0, indicating no prior exposure.  All individuals in the Susceptible compartment are able to be infected, but to varying degrees, based on their immune history, vaccination, and waning status.  

The Exposed and Infected compartments function similarly to that of other ODE mechanistic models, and for traceability, there is also a hidden cumulative compartment called C which tracks all infections in the model. Any time an individual enters the exposed state, they are added to the C compartment. The cumulative compartment has no outflow, meaning that its population can exceed the population of the model assuming enough infections. Thus, it should be used for things like incidence and cumulative infections.  

## Dimensionality: Age, Immune History, Vaccination, Waning, and Infected by 

This model assumes, in many places, a 4-dimensional compartment. In the case of A Susceptible compartment, the schema is assumed to be age bin, immune history, vaccination status, and waning. For Exposed and Infected compartments, the waning dimension is unused, as waning is only used to calculate the relative protection against infection, so it is replaced with an “infected by” dimension, indicating what strain the individuals are currently exposed or infected with.  