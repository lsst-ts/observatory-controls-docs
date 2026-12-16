.. This is a template for operational procedures. Each procedure will have its own sub-directory. This comment may be deleted when the template is copied to the destination.

.. Review the README in this procedure's directory on instructions to contribute.
.. Static objects, such as figures, should be stored in the _static directory. Review the _static/README in this procedure's directory on instructions to contribute.
.. Do not remove the comments that describe each section. They are included to provide guidance to contributors.
.. Do not remove other content provided in the templates, such as a section. Instead, comment out the content and include comments to explain the situation. For example:
	- If a section within the template is not needed, comment out the section title and label reference. Include a comment explaining why this is not required.
    - If a file cannot include a title (surrounded by ampersands (#)), comment out the title from the template and include a comment explaining why this is implemented (in addition to applying the ``title`` directive).

.. Include one Primary Author and list of Contributors (comma separated) between the asterisks (*):
.. |author| replace:: *Amanda Ibsen*
.. If there are no contributors, write "none" between the asterisks. Do not remove the substitution.
.. |contributors| replace:: *Write your name here*

.. This is the label that can be used as for cross referencing this procedure.
.. Recommended format is "Directory Name"-"Title Name"  -- Spaces should be replaced by hyphens.

.. Each section should includes a label for cross referencing to a given area.
.. Recommended format for all labels is "Title Name"-"Section Name" -- Spaces should be replaced by hyphens.
.. To reference a label that isn't associated with an reST object such as a title or figure, you must include the link an explicit title using the syntax :ref:`link text <label-name>`.
.. An error will alert you of identical labels during the build process.

.. _Control-System-Upgrade-Deployment-Activities-Minimal-Testing:

###########################
Minimal Testing
###########################

After OS Updates or Incremental Upgrades in the Test Stands, it is important to conduct some minimal testing to ensure that everything is functional. 

#. In the case of an OS/K8s upgrades, both telescopes need to be tested to ensure they are able to track and take images.
#. In the case of an Incremental Upgrade:

   * It is important to ensure that all the new topics (if any) were created. This can be done both through Kafdrop and by looking at the logs in the ``schema-registry`` pod in ``sasquatch``.
   * The CSCs affected should be cycled through states, to ensure that they don't go into ``FAULT`` and that the correct topics get populated.
   * If components in either of the telescopes were affected, it is necessary to test that the one that was updated can still track and take images.


#. To get AT to track and take images:

   * Run ``auxtel/enable_atcs.py`` in LOVE.
   * Run ``auxtel/enable_lattis.py``.
   * Run ``auxtel_housekeeping.py``. This can be done either through nublado or through ``argo-workflows``.
   * Load the playlist. You can do this by running the ``run_command.py`` script in LOVE with the following configuration::

      component: ATCamera
      cmd: play
      parameters:
         playlist: bias
         repeat: true

   * Run ``auxtel/prepare_for/onsky.py``.
   * Run ``auxtel/track_target.py``. One possible configuration is::

      slew_icrs:
      dec: -20
      ra: 18

   * Run ``auxtel/take_image_latiss.py``. One possible configuration is::

      nimages: 5
      image_type: BIAS
      program: IntegrationTesting
      reason: minimal_testing 

   * Ensure that the images have been properly ingested. You can do this in Chronograf by checking the ``LATISS Exposure Table``, ``LATISS Header Status``and ``LATISS OODS ingest status`` dashboards.

   * Remember to run ``auxtel/stop_tracking.py`` after.

   * Once the testing is done, run ``auxtel/standby_atcs.py`` to leave the test stand in its default state.

#. To get MT to track and take images:

   * Run ``maintel/enable_atcs.py`` in LOVE.
   * Run ``maintel/enable_lsstcam.py``.
   * Run ``maintel_housekeeping.py``. This can be done either through nublado or through ``argo-workflows``.
   * Load the playlist. You can do this by running the ``run_command.py`` script in LOVE with the following configuration::

      component: MTCamera
      cmd: play
      parameters:
         playlist: lsstcam-20250530
         repeat: true

   * Run ``maintel/home_both_axes.py``
   * Run ``maintel/enable_hexapod_compensation_mode.py``
   * Run ``maintel/mtdome/open_dome.py``
   * Run ``maintel/mtdome/enable_dome_following.py``
   * Run ``maintel/m1m3/raise_m1m3.py``. In the test stands this script will not work at low elevations (it will hang). Raising it usually wors at 0 degrees azimuth and 80 degrees elevation. 
   * Run ``maintel/track_target.py``. One possible configuration is::

      target_name: HD164461
      rot_value: 80.0
      rot_type: PhysicalSky
      track_for: 30

   * Run ``maintel/take_image_lsstcam.py``. One possible configuration is::

      exp_times: 30
      nimages: 5
      image_type: "ACQ"
      reason: minimal_testing

   * Ensure that the images have been properly ingested. You can do this in Chronograf by checking the ``LSSTCam Exposure Table``, ``LSSTCam Header Status``and ``LSSTCam OODS ingest status`` dashboards.
   * Ensure that the images appear in RubinTv. Some retrieval failures are to be expected, due to BTS performance. This will be fixed in the future.
   * Remember to run ``maintel/stop_tracking.py`` or ``maintel/csc_end_of_night.py``.

#. There are some site specific variations (:ref:`TTS <Deployment-Activities-TTS-Minimal-Testing>`).
