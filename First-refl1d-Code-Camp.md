# Refl1d Code Camp

We will be holding a small refl1d code camp at SNS in September 2024.

The refl1d package is firmly established as one of the main community tools for fitting reflectometry data. It is a flexible package that allows us to build complex models for both magnetic and non-magnetic specular reflectometry. 


Within the last year, the developers of refl1d have started working on a browser-based application that lets users optimize their models. This application can run both locally on a user’s computer and be hosted as a web application. It offers rich functionality to optimize and visualize existing models. This code camp aims to jump-start that community effort by assembling representatives from different facilities to work together on the application. 

## Dates
September 9 to 12 2024

## Registration
Information will be available here: https://conference.sns.gov/event/441/

## Accommodation
People are staying at various hotels in Oak Ridge

## Work packages
_(tentative)_
* **Release bumps dataclass branch as main** (publish to pypi) (Kienzle)
  * document changes
  * check conda-forge status
* **Release webview branch of refl1d as main** (publish to pypi) (Kienzle + Maranville)
  * document changes
  * register new conda-forge feedstock for refl1d
* Defining an API for post-fit processing of parameter population statistics (generating graphs etc.)
* First pass at implementing a model-selection framework (nested sampler?) (Caruana)
* capturing fit output programmatically (Krzywon)
* Adding features to the model-builder 
* Implement half-polarized probe, that sums e.g. ++ and +- theory xs to compare to `+` summed data (Caruana)
* document:
  * oversampling: what it does, how to choose the right sampling density
  * different interpretations of roughness at an interface for Nevot-Croce (blending) vs. microsteps (rotation) in magnetic samples
* manually merge recent changes to `master` branch into `webview` (bugfixes)
* Document/refactor existing layer types that are not commonly known/used.
* Refactor "export" (Maranville)
* merge cuda library backend (Maranville)
* improvements to file access
  * remember working directory between starts
* Create a new repo for curated examples to be used as a started point or for LLM training
* implement "resume fit" for DREAM (Dave)
* formalize "custom plot" for Fitness/Experiment classes (custom plot panels in GUI)

## Organizers
- Brian Maranville [NIST]
- Andrew Caruana [ISIS]
- Mat Doucet [ORNL - local organizer]
