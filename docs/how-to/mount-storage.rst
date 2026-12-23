Mount Persistent Storage (vFolder)
==================================

Use this guide to attach a virtual folder (vFolder) to a compute session
so datasets and model checkpoints persist after the session terminates.

Step 1: Create a vFolder
------------------------

Create a new vFolder named ``my-datasets``:

.. code-block:: bash

   backend.ai vfolder create my-datasets default

Step 2: Mount the vFolder to a Session
--------------------------------------

Pass the ``-v`` flag when launching a compute session:

.. code-block:: bash

   backend.ai run --name training-job \
     -r cpu=2 -r mem=8g -r cuda.device=1 \
     -v my-datasets:/home/work/datasets \
     cr.backend.ai/stable/python-pytorch:2.4-py311-cuda12.1

Step 3: Verify the Mount
------------------------

Inside the running session, list the contents of the mounted directory:

.. code-block:: bash

   ls -la /home/work/datasets
