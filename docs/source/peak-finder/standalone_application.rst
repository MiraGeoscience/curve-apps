.. _peak_finder_standalone_application:

Standalone Application
======================

The standalone application contains no visualization and operates on the entire
data object.


General Parameters
------------------

.. _general_parameters:

.. figure:: ../images/peak_finder/standalone/general_parameters.png

   General parameters section of the peak finder ui.json.

Object
^^^^^^

Input curve of survey object to be processed by the peak finder application.

Data group
^^^^^^^^^^

Data group within the survey object to be processed by the peak finder application.

Colour
^^^^^^

Colour to be used for the output data group and anomaly picks.

Export all markers
^^^^^^^^^^^^^^^^^^

Whether to export the peaks, inflections, and troughs detected on every channel. If set to False, only the grouped anomalies will be exported.

Create trend lines
^^^^^^^^^^^^^^^^^^

Whether to create trend lines for the grouped anomalies. If set to False, no trend lines will be created.


Detection Parameters
--------------------

Parameters that control the detection of anomalies along individual data channels. These parameters are described in detail in the :ref:`Methodology <methodology>` section.


.. figure:: ../images/peak_finder/standalone/ui.png

   Detection parameters section of the peak finder ui.json.

- :ref:`Smoothing window <Smoothing>`
- :ref:`Minimum Amplitude (%) <Minimum Amplitude>`
- :ref:`Minimum Value <Minimum Data Value>`
- :ref:`Minimum Width (m) <Minimum Width>`
- :ref:`Max Peak Migration (m) <Maximum Peak Migration>`
- :ref:`Minimum # Channels <Minimum number of channels>`
- :ref:`Merge # Peaks <Merge N Peaks>`
- :ref:`Max Separation <Max Group Separation>`

Masking Data
^^^^^^^^^^^^

Provide an Mask (boolean) data object to focus the peak finder process on an area
of interest.
