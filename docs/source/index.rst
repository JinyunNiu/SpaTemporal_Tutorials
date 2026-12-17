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

#### If CPU only ####
conda install -y pytorch==2.2.2 torchvision==0.17.2 torchaudio==2.2.2 cpuonly -c pytorch
pip install torch-geometric==2.6.1
pip install torch-scatter==2.1.2 torch-sparse==0.6.18 torch-cluster==1.6.3 torch-spline-conv==1.2.2 -f https://data.pyg.org/whl/torch-2.2.0+cpu.html

#### If GPU available ####
conda install -y pytorch==2.2.2 torchvision==0.17.2 torchaudio==2.2.2 pytorch-cuda=12.1 -c pytorch -c nvidia
pip install torch-geometric==2.6.1
pip install torch-scatter==2.1.2 torch-sparse==0.6.18 torch-cluster==1.6.3 torch-spline-conv==1.2.2 -f https://data.pyg.org/whl/torch-2.2.0+cu121.html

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
