# stillpalm-acquisition

> **Work in progress.** The code is being cleaned up and will be released with the stillPALM preprint.

Acquisition software for the stillPALM microscope, built to record single-molecule localization data (PALM / sptPALM) in living *Arabidopsis* roots.

## What it does

- Runs PALM acquisitions through [Micro-Manager](https://micro-manager.org/) / [Pycro-Manager](https://github.com/micro-manager/pycro-manager), with a Qt interface.
- Interleaves cycles of single-molecule frames with transmitted-light frames, which are used afterwards to correct root drift and growth.
- Records a second camera in sync with the main camera through hardware triggering (NI-DAQ).
- Controls the 405 nm photoactivation laser, with a hard current limit, and the transmitted-light LED.
- Writes a protocol file with all acquisition settings next to the data.

## Status

Built and tested on one instrument (Windows, Micro-Manager 2). Device names and paths are still specific to that setup.

## Related

- stillPALM paper (in preparation)
- Analysis code: released with the preprint

## Contact

Nathan Ronceray, LP2N / LBM, Université de Bordeaux. [ORCID](https://orcid.org/0000-0001-8069-2411)
