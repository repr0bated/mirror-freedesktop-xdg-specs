.. _org.freedesktop.StatusIcon:

==========================
org.freedesktop.StatusIcon
==========================

-----------
Description
-----------

.. _org.freedesktop.StatusIcon Description:

Interface for application exposed status icons



----------
Properties
----------

.. org.freedesktop.StatusIcon Properties:

org.freedesktop.StatusIcon:Id
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    Id readable s


Unique identifier for the icon. This is only informative and MAY be used sorting purposes.



org.freedesktop.StatusIcon:Category
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    Category readable u


General category of icon. This MAY be used for sorting purposes and MUST NOT change the presentation.
Currently defined categories are:

- ``0``: Application (default): The item describes the status of a generic application, for instance the current state of a media player.
- ``1``: Communications: The item describes the status of communication oriented applications, like an instant messenger or an email client.
- ``2``: SystemServices: The item describes services of the system not seen as a stand alone application by the user, such as an indicator for the activity of a disk indexing service.
- ``3``: Hardware: The item describes the state and control of a particular hardware, such as an indicator of the battery charge or sound card volume control.




org.freedesktop.StatusIcon:Title
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    Title readable s


Descriptive title for the application, this MAY be shown by the host



org.freedesktop.StatusIcon:ToolTip
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    ToolTip readable s


Tooltip text to show on hover, this MAY be shown by the host



org.freedesktop.StatusIcon:Icon
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    Icon readable v


The icon to show on the host.

Its format is a serialized icon (see `g_icon_serialize()`).
The portal only accepts serialized GThemedIcon and GBytesIcons.

Both of these have the form (sv). For themed icons, the string is "themed", and the value is
an array of strings containing the icon names. For bytes icons, the string is "bytes", and
the value is a bytestring containing the icon data in png, jpeg or svg form.
For historical reasons, it is also possible to send a simple string for themed icons with a single icon name.

There may be further restrictions on the supported kinds of icons.




org.freedesktop.StatusIcon:ItemIsMenu
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    ItemIsMenu readable b


The icon only supports the context menu, the visualization should prefer showing the menu instead of Activate()



org.freedesktop.StatusIcon:Menu
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    Menu readable o


Exported org.gtk.Menus object or empty string if none.
See https://wiki.gnome.org/Projects/GLib/GApplication/DBusAPI#org.gtk.Menus
TODO: This needs to have a good Qt story. Something exists here: https://github.com/KDE/plasma-workspace/tree/master/gmenu-dbusmenu-proxy



-------
Methods
-------

.. org.freedesktop.StatusIcon Methods:

org.freedesktop.StatusIcon.Activate
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    Activate (
      IN platform_data a{sv}
    )



Called when the icon received a primary (left) or middle click.
Currently defined keys for ``platform_data``:

- ``desktop-startup-id`` (string): The same value as would be stored in the DESKTOP_STARTUP_ID environment variable, as specified by the `Startup Notification Protocol Specification <https://specifications.freedesktop.org/startup-notification-spec/startup-notification-latest.txt>`_.
- ``activation-token`` (string): The same value as would be stored in the XDG_ACTIVATION_TOKEN environment variable, as specified by the `XDG Activation protocol for Wayland <https://gitlab.freedesktop.org/wayland/wayland-protocols/-/tree/main/staging/xdg-activation>`_.



platform_data
  Platform specific data.



org.freedesktop.StatusIcon.Scroll
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    Scroll (
      IN delta i
    )



Called on mouse scroll while over the icon.


delta
  ``-1`` when a scroll down event happens and ``+1`` for a scroll up event.


