.. _CC-Xas-Structure:

=============================
X-ray Absorption Spectroscopy
=============================

.. index::
   CC-Xas-Introduction
   CC-Xas-Definitions
   CC-Xas-Base-Classes

.. _CC-Xas-Introduction:

Introduction
############

These are a set of contributed definitions to describe X-ray absorption spectroscopy (XAS) experiments,
in which the absorption coefficient of a sample is measured as a function of the incident photon energy
across one or more absorption edges.

The generic :ref:`NXxas` application definition holds the energy axis and the processed absorption
intensity that are common to every XAS experiment. Technique-specific application definitions extend
:ref:`NXxas` to capture the detection mode and the metadata that a given technique requires.

.. _CC-Xas-Definitions:

Application Definitions
#######################

:ref:`NXxas`
    Generic application definition for X-ray absorption spectroscopy. It stores the incident photon
    energy and the processed absorption intensity, and serves as the base that the technique-specific
    definitions below extend.

:ref:`NXxas_trans`
    X-ray absorption measured in transmission, where the absorption coefficient follows the
    Beer-Lambert law :math:`\mu(E)\,t = -\ln(I/I_0)`.

.. _CC-Xas-Migration:

Migrating from the legacy NXxas definition
###########################################

The previous :ref:`NXxas` definition described raw detector signals. The revised definition
requires an absorption spectrum. You can keep the original measurements in the file, but
you may need additional metadata and processing to produce a valid entry.

#. Choose the definition that matches the acquisition mode. If ``NXdata/mode`` was
   ``Transmission``, set ``NXentry/definition`` to ``NXxas_trans``. Use ``NXxas`` when
   no technique-specific definition applies.
#. Keep the sample name in ``NXsample/name``. Add ``element/symbol`` and ``edge/name``
   directly under the entry to identify the absorbing element and edge.
#. Store the energy axis at ``NXentry/energy`` and specify the units. If
   ``NXinstrument/monochromator/energy`` already contains this axis, you can link to
   that dataset without copying it.
#. Use ``NXinstrument/i0/data`` for the incident beam previously recorded in
   ``NXinstrument/incoming_beam/data``. Check which signal was recorded in
   ``NXinstrument/absorbed_beam/data``. For a transmitted beam, use
   ``NXinstrument/itrans/data``. You can retain ``NXmonitor`` for counting information.
#. Store the absorption spectrum at ``NXentry/intensity`` and set the required
   ``@provenance`` attribute. For transmission absorbance, calculate :math:`-\ln(I/I_0)`
   from the measured transmitted and incident intensities. In this example, set
   ``@provenance`` to ``measured`` and the recommended ``@type`` to ``absorbance``.
   You can describe corrections and other processing steps in ``processing``.
#. In ``NXdata``, link ``energy`` and ``intensity`` to the corresponding entry fields.
   Replace the legacy ``absorbed_beam`` plot signal by setting ``@signal`` to
   ``intensity``. For a single spectrum, set ``@axes`` to ``energy`` and
   ``@energy_indices`` to 0.

.. _CC-Xas-Base-Classes:

Base Classes
############

:ref:`NXelement`
    A chemical element of the periodic table.

:ref:`NXabsorption_edge`
    An X-ray absorption edge, which arises from the excitation of an atom to a state with a core
    vacancy: when the incident photon energy reaches the threshold for this excitation, the
    absorption spectrum shows a sharp discontinuity.

:ref:`NXemission_line`
    An emission line, which arises from the radiative decay of an atom with a core vacancy: an
    electron from a higher level fills the vacancy and a photon is emitted with an energy
    characteristic of the element.

:ref:`NXauger_line`
    An Auger line, which arises from the non-radiative decay of an atom with a core vacancy: an
    electron from a higher level fills the vacancy and another electron, the Auger electron, is
    ejected with a kinetic energy characteristic of the element.

