# Scientific code lives in notebooks. The check targets never start training.
PYTHON ?= python3.11
VENV ?= $(CURDIR)/.venv
PY := $(VENV)/bin/python
STUDY := Landscape_research
REQUIREMENTS := requirements.txt
export PYTHONNOUSERSITE := 1
export PYTHONPATH :=
export IPYTHONDIR := $(VENV)/var/ipython
export JUPYTER_CONFIG_DIR := $(VENV)/var/config
export JUPYTER_RUNTIME_DIR := $(VENV)/var/jupyter
export MPLCONFIGDIR := $(VENV)/var/matplotlib
export MPLBACKEND := Agg
export PIP_DISABLE_PIP_VERSION_CHECK := 1

ifeq ($(shell uname -sm),Darwin arm64)
REQUIREMENTS := requirements-macos-arm64.lock
# Reuse the bundled OpenMP runtime without changing system libraries.
OMP_DIR := $(VENV)/lib/python3.11/site-packages/sklearn/.dylibs
RUN_ENV := env DYLD_FALLBACK_LIBRARY_PATH="$(OMP_DIR)"
endif

# IPython executes the notebook in a fresh process, prints errors and returns
# a nonzero exit code without opening a network socket or saving cell outputs.
RUN := $(RUN_ENV) $(PY) -m IPython --quick --HistoryManager.enabled=False --colors=nocolor

export LANDSCAPE_REFERENCE_XLSX := $(CURDIR)/data/41467_2019_12130_MOESM7_ESM.xlsx
export OMP_NUM_THREADS := 1
export MKL_NUM_THREADS := 1
export OPENBLAS_NUM_THREADS := 1
export VECLIB_MAXIMUM_THREADS := 1
export BLIS_NUM_THREADS := 1
export NUMEXPR_NUM_THREADS := 1

NOTEBOOKS := overnight-models overnight-alternatives overnight-signs overnight-signs-long \
             overnight-scaling overnight-recovery overnight-report additional-replication \
             additional-marginals additional-distance additional-joint additional-report short-report

.PHONY: help setup run check reproduce
help:
	@echo "make setup       Create the local Python 3.11 environment"
	@echo "make check       Verify the unmodified snapshot with SHA-256"
	@echo "make reproduce   Recalculate from saved runs in dependency order"
	@echo "make run NOTEBOOK=Landscape_research/additional-report.ipynb"

setup:
	@test -x $(PY) || "$(PYTHON)" -m venv "$(VENV)"
	@$(PY) -m pip install -r $(REQUIREMENTS)
	@$(PY) -m pip check

check:
	@shasum -a 256 -c SHA256SUMS > /dev/null
	@echo "All snapshot checksums match."

run:
	@test -f "$(NOTEBOOK)"
	@$(RUN) "$(NOTEBOOK)"

reproduce:
	@set -e; for nb in $(NOTEBOOKS); do \
		echo "Running $$nb"; \
		$(RUN) "$(STUDY)/$$nb.ipynb"; \
	done
