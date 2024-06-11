# Overview

This is one of the bonsai pipelines for identifying known pulsars from bonsai’s trigger.

## Method

1. Read BFM and bonsai results
    1. from BFM: beam0, 2D information (elevation of each row), beam size
    2. from bonsai results: trigger time, beamID, DM
    3. misalignment angle
2. Derive the distribution of beam
    1. BFM, misalignment angle
3. Calculate RA, Dec
    1. Necessary information: beam distributions, trigger time, beamID
4. Match with ATNF pulsar catalogue
    1. Necessary information: RA, Dec, DM


**Codes WIP**