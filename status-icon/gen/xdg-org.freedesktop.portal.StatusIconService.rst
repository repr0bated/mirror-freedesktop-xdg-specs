.. _org.freedesktop.portal.StatusIconService:

========================================
org.freedesktop.portal.StatusIconService
========================================

-----------
Description
-----------

.. _org.freedesktop.portal.StatusIconService Description:

Portal interface that registers status icons.



----------
Properties
----------

.. org.freedesktop.portal.StatusIconService Properties:

org.freedesktop.portal.StatusIconService:IconPreferences
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    IconPreferences readable a{sv}


This property is gathered from the host to express

preferences for sent icons.

It should include these defined keys:

- ``"size"`` (integer): Preferred size of icons in pixels assuming equal height and width, e.g. 24
- ``"dpi-scale"`` (integer): DPI scale e.g. 2. Assumed `1` if missing.
- ``"symbolic"`` (bool): If symbolic icons are preferred. Assumed `true` if missing.

The expected size of icons are typically 24px, 32px, or 48px.



-------
Methods
-------

.. org.freedesktop.portal.StatusIconService Methods:

org.freedesktop.portal.StatusIconService.RegisterStatusIcon
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    RegisterStatusIcon (
      IN app_id s,
      IN path o
    )



Registers a new status icon.
It is very possible that this never results in a registered icon.
The user could deny its permission, a host service may not be running,
or there could be a delay and it appears later (when a service starts).

Note that ``app_id`` cannot be a different suffix than the sandboxes app id
in the case of sandboxed applications.

Thus you must listen to StatusIconRegistrationChanged to know if a
status icon has actually been registered on the host.



app_id
  Application ID

path
  The path for the exported icon



org.freedesktop.portal.StatusIconService.UnregisterStatusIcon
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    UnregisterStatusIcon (
      IN app_id s,
      IN path o
    )



Removes a status icon.
Note that ``app_id`` cannot be a different suffix than the sandboxes app id
in the case of sandboxed applications.



app_id
  Application ID

path
  The path for the exported icon


-------
Signals
-------

.. org.freedesktop.portal.StatusIconService Signals:

org.freedesktop.portal.StatusIconService::StatusIconRegistrationChanged
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    StatusIconRegistrationChanged (
      app_id s,
      path o,
      registered b
    )



Send to the application when the status icon becomes registered
with the host or when registration is lost/removed.

This is the point where applications can make assumptions that this
status icon is visible and should be used.



app_id
  App id of the application

path
  the path of the exported status icon

registered
  The current state of the status icon on the host



org.freedesktop.portal.StatusIconService::ActionInvoked
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    ActionInvoked (
      app_id s,
      id s,
      action s,
      parameter av
    )




for the action, if one was specified

Send to the application when a non-exported action is
activated.



app_id
  App id of the application

id
  the application-provided ID for the status icon

action
  the name of the action

parameter
  array which will contain the target parameter


