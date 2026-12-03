# Hyrax Lessons and Training Materials

This collection of notebooks and examples demonstrates how to use Hyrax, specifically using the [hyrax_seldon](https://github.com/lincc-frameworks/hyrax_seldon) integration to run data through the [SELDON](https://github.com/skai-institute/seldon) with Hyrax.

## Running the Notebooks

Install the notebooks to your HPC or runtime environment of your choice by cloning this repo. The model weights and test parquet file should be downloaded automatically if you have `git lfs` on your system, but you might need to get those seperately with a `git lfs pull`, or if you don't have `git lfs` by manually downloading from the github webpage.

### Setting Up Kernel
- Create a new conda environment with `conda create -n <YOUR_ENV_NAME> python=3.12`
- Clone the `hyrax_seldon` repo with `git clone https://github.com/lincc-frameworks/hyrax_seldon.git`
- Install the dependencies with `cd hyrax_seldon && pip install -e .`
- Install the jupyter kernel with `python -m ipykernel install --user --name=<YOUR_ENV_NAME>`

## The Notebooks
Ranked roughly in order from simplest to most complex use case, if you're trying to run through them to get acquainted with `hyrax` and `SELDON`, but otherwise feel free to play around with all of them.

1. hyrax_and_seldon - Basic intro notebook that runs a small toy dataset through `SELDON` using `hyrax`. Contains some basics for using `hyrax` to help you get used to the workflow and could be a good starting point for your own data exploration.
2. edp2_vis - Using the eDP2 to demonstrate some of `hyrax`'s visualization tools.
3. edp2_example - Take data from Rubin's eDP2 using `lsdb` and HATS and stream it through `SELDON` using `hyrax`, then run those results through a dimension reduction with visualizations.
4. lasair_example - Get alerts from the lasair broker and stream them through `SELDON` using `hyrax`.