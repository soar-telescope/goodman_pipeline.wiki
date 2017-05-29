# Introduction
The main goal of the Goodman Pipelines is to have a tool that let us, without too much effort, have reduced data very quick enough. At the Final version we plane to have the following.
- [x] Basic CCD Reduction (bias, flat, etc)
- [x] Spectrum Identification
- [x] Spectrum Tracing
- [x] Spectrum Extraction (sum within aperture and background subtraction)
- [ ] Optimal Extraction
- [x] Wavelength Calibration (Interactive and Automatic)
- [ ] Flux Calibration

The ticked options are already implemented and the others are planned to be complete for the version 1.0 release.

# Operation
The pipeline is split in two parts, `redccd` and `redspec` (short for _reduce CCD_ and _reduce spectrum_). They have to be run in sequence, there is a plan to create a single one that can handle either spectra or images.

For help use the argument `-h` or `--help`.

```shell
    $ redccd --help
    .
    # or
    .
    $ redspec --help
```
# REDCCD


```shell
    $ redccd -h
    usage: redccd [-h] [-c] [--ignore-bias] [--auto-clean] [--saturation <Value>]
                  [--raw-path raw_path] [--red-path red_path] [--debug]    
                  [--log-to-file] [--flat-normalize <Normalization Method>]
                  [--flat-norm-order <Order>]
    
    PyGoodman CCD Reduction - CCD reductions for Goodman spectroscopic data
    
    optional arguments:
      -h, --help            show this help message and exit
      -c, --cosmic          Clean cosmic rays from science data.
      --ignore-bias         Ignore bias correction
      --auto-clean          Automatically clean reduced data directory
      --saturation <Value>  Saturation limit. Default to 55.000 ADU (counts)
      --raw-path raw_path   Path to raw data.
      --red-path red_path   Path to reduced data.
      --debug               Show detailed information of the process.
      --log-to-file         Write log to a file.
      --flat-normalize <Normalization Method>
                            Chose a method to normalize the flat for spectroscoy.
                            Choices are: mean, simple (model) and full (fits model
                            to each line).
      --flat-norm-order <Order>
                            Defines the order of the model to be fitted.
    
```

You can simply run `redccd` alone and it will work with certain defaults.

```shell
    --cosmic              False
    --ignore-bias         False
    --auto-clean          False
    --debug               False
    --log-to-file         False
    --saturation          55000
    --raw-path            ./
    --red-path            ./RED/
    --flat-normalize      simple
    --flat-norm-order     15
```

So, `--raw-path` is the directory where your data is located and if you don't put any `--red-path` it will try to use `$(--raw-path)/RED`


# REDSPEC


