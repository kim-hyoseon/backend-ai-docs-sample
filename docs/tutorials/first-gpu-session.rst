Launch Your First GPU Compute Session
=====================================

In this tutorial, you will authenticate with a Backend.AI cluster,
launch a GPU-enabled compute session, and verify GPU availability.

Prerequisites
-------------

- An active Backend.AI account with access to a GPU resource group
- Python 3.10 or later installed locally
- The ``backend.ai-client`` CLI package installed

Step 1: Configure Endpoint and Credentials
------------------------------------------

Set your cluster endpoint and API key as environment variables:

.. code-block:: bash

   export BACKEND_ENDPOINT="[https://api.example.com](https://api.example.com)"
   export BACKEND_ACCESS_KEY="<YOUR_ACCESS_KEY>"
   export BACKEND_SECRET_KEY="<YOUR_SECRET_KEY>"

Verify the connection:

.. code-block:: bash

   backend.ai config

Step 2: Start a GPU Compute Session
-----------------------------------

Launch a PyTorch session with 1 CPU core, 4 GiB of memory, and 1 GPU
device:

.. code-block:: bash

   backend.ai run --name my-first-gpu \
     -r cpu=1 -r mem=4g -r cuda.device=1 \
     cr.backend.ai/stable/python-pytorch:2.4-py311-cuda12.1 \
     -c "nvidia-smi"

Step 3: Check Session Status and Output
---------------------------------------

Inspect the session list to confirm your job ran cleanly:

.. code-block:: bash

   backend.ai ps

When the session status shows ``TERMINATED``, you can remove the
completed session record if no longer needed:

.. code-block:: bash

   backend.ai rm my-first-gpu
