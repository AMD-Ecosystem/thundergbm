.. meta::
   :description: Install ThunderGBM with ROCm support for AMD GPUs
   :keywords: amd, rocm, finance, financial, fintech, algorithm, gpu, install, setup, env, docker, pip, package, quick, start, lib

***************************
Install ThunderGBM with pip
***************************

.. _thundergbm-install-prerequisites:

Prerequisites
=============

Before proceeding, ensure that you have installed a supported ROCm version,
operating system, and Python version that are compatible with the ROCm Finance
libraries. Verify that your system includes a supported AMD Instinct GPU For
guidance, see `ROCm finance installation prerequisites
<https://rocm.docs.amd.com/projects/rocm-finance/en/latest/install/prerequisites.html>`__.

For a consistent and streamlined setup experience, it's recommended to use
a ROCm development environment Docker container. See `Install ROCm Finance
<https://rocm.docs.amd.com/projects/rocm-finance/en/latest/install/install.html>`__
for instructions.

Install using pip
==========================

Install the ROCm-enabled ThunderGBM library using the hash-locked requirements
file published with the `ThunderGBM 0.3.16 GitHub release
<https://github.com/AMD-Ecosystem/thundergbm/releases/tag/0.3.16>`__. The file pins
the ThunderGBM wheel from the AMD-hosted PyPI repository and every public dependency
to an exact version and SHA-256 hash, so pip installs the same tested set of
packages on every system.

Choose the requirements file that matches the ROCm version on your system.

.. tab-set::

   .. tab-item:: ROCm 7.0.2
      :sync: rocm7

      .. code-block:: shell

         pip install --require-hashes --index-url https://pypi.org/simple \
            -r https://github.com/AMD-Ecosystem/thundergbm/releases/download/0.3.16/requirements-thundergbm-rocm-7.0.2.txt

   .. tab-item:: ROCm 6.4.4
      :sync: rocm6

      .. code-block:: shell

         pip install --require-hashes --index-url https://pypi.org/simple \
            -r https://github.com/AMD-Ecosystem/thundergbm/releases/download/0.3.16/requirements-thundergbm-rocm-6.4.4.txt

Verify your installation
------------------------

Use ``pip show`` to verify your installation:

.. code-block:: shell

   pip show -v thundergbm

.. dropdown:: Example output

   .. code-block:: shell-session

      Name: thundergbm
      Version: 0.3.16
      Summary: A Fast GBM Library on GPUs and CPUs with ROCm support
      Home-page: https://github.com/rocm/thundergbm
      ... [output truncated]

After installing ThunderGBM, import and use the library. For example:

.. code-block:: python

   from thundergbm import TGBMClassifier
   clf = TGBMClassifier()
