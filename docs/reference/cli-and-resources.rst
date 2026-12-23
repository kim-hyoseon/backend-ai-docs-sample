CLI and Resource Options
========================

Commonly used ``backend.ai`` CLI subcommands and resource allocation
flags for compute sessions.

Core CLI Commands
-----------------

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Command
     - Description
   * - ``backend.ai config``
     - Display current API endpoint, access key, and active user configuration.
   * - ``backend.ai run``
     - Create and start a compute session with specified image and resources.
   * - ``backend.ai ps``
     - List active and recently terminated compute sessions.
   * - ``backend.ai rm <name>``
     - Terminate or remove a compute session by name or ID.
   * - ``backend.ai vfolder create``
     - Create a persistent virtual folder for datasets or checkpoints.

Resource Flags (``-r``)
-----------------------

.. list-table::
   :header-rows: 1
   :widths: 25 25 50

   * - Flag Key
     - Example Value
     - Purpose
   * - ``cpu``
     - ``-r cpu=2``
     - Number of virtual CPU cores allocated to the container.
   * - ``mem``
     - ``-r mem=8g``
     - Memory limit assigned to the session (e.g., ``4g``, ``16g``).
   * - ``cuda.device``
     - ``-r cuda.device=1``
     - Number of full NVIDIA GPU devices requested.
   * - ``cuda.shares``
     - ``-r cuda.shares=0.5``
     - Fractional GPU allocation when GPU virtualization is enabled.
