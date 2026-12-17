.. SpaTemporal documentation master file, created by
   sphinx-quickstart on Thu Jun  4 17:14:00 2026.
   You can adapt this file completely to your liking, but it should at least
   contain the root `toctree` directive.

SpaTemporal: a deep temporal-aware framework for developmental trajectory reconstruction from spatiotemporal transcriptomics
=======================================

.. toctree::
   :hidden:

   Home <self>

.. toctree::
   :caption: Tutorials
   :maxdepth: 1

   Tutorial_Align_MOE
   Tutorial_Align_Axolotl
   Tutorial_Align_Alzheimer
   Tutorial_Integration_MOE
   Tutorial_Integration_MOB
   Tutorial_Integration_Axolotl
   Tutorial_Integration_Alzheimer
   Tutorial_Trajectory_MOE
	

Overview of SpaTemporal
==================
.. image:: SpaTemporal_overview.jpg
   :width: 600

Installation
============
First clone the repository.

.. code-block:: python

   https://github.com/JinyunNiu/SpaTemporal.git
   cd SpaTemporal-main/SpaTemporal-main

It's recommended to create a separate conda environment for running SpaTemporal:

.. code-block:: python

   #create an environment called SpaTemporal
   conda create -n SpaTemporal python=3.9

   #activate your environment
   conda activate SpaTemporal

**CPU only**

.. code-block:: bash

   python -m pip install torch==2.2.2 torchvision==0.17.2 torchaudio==2.2.2 \
       --index-url https://download.pytorch.org/whl/cpu

   sed 's/+pt22cu121/+pt22cpu/g' requirements.txt > requirements-cpu.txt

   python -m pip install -r requirements-cpu.txt \
       -f https://data.pyg.org/whl/torch-2.2.0+cpu.html

**NVIDIA GPU (CUDA 12.1)**

.. code-block:: bash

   python -m pip install torch==2.2.2 torchvision==0.17.2 torchaudio==2.2.2 \
       --index-url https://download.pytorch.org/whl/cu121

   python -m pip install -r requirements.txt \
       -f https://data.pyg.org/whl/torch-2.2.0+cu121.html

Install all the required packages.

.. code-block:: python

   pip install -r requirements.txt

The torch-geometric library is used for building Graph Neural Networks. For a detailed installation process, you can refer to https://pytorch-geometric.readthedocs.io/en/latest/index.html, or refer to https://pytorch-geometric.com/whl/ for installation via offline wheels.

The rpy2 and mclust are used for mclust clustering. For installation details, please refer to https://pypi.org/project/rpy2/ and https://cran.r-project.org/web/packages/mclust/index.html.

The scikit-misc is used to support the data preprocessing part of Scanpy. However, version mismatches may cause errors during actual use. Please use the following code to install it:

.. code-block:: python

   pip install -i https://test.pypi.org/simple/ "scikit-misc==0.2.0rc1"

Install SpaTemporal.
	
.. code-block:: python

   python setup.py build
   python setup.py install

Citation
========
