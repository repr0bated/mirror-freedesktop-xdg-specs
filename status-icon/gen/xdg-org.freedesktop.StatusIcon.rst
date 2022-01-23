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





org.freedesktop.StatusIcon:Category
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    Category readable u





org.freedesktop.StatusIcon:Title
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    Title readable s





org.freedesktop.StatusIcon:ToolTip
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    ToolTip readable s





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




org.freedesktop.StatusIcon:Menu
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    Menu readable o


Exported org.gtk.Menus object or empty string if none.
See https://wiki.gnome.org/Projects/GLib/GApplication/DBusAPI#org.gtk.Menus

TODO: This needs to have a good Qt story.
Something exists here: https://github.com/KDE/plasma-workspace/tree/master/gmenu-dbusmenu-proxy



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

- desktop-startup-id (string): The same value as would be stored in the DESKTOP_STARTUP_ID environment variable, as specified by the Startup Notification Protocol Specification.
- activation-token (string): The same value as would be stored in the XDG_ACTIVATION_TOKEN environment variable, as specified by the XDG Activation protocol for Wayland.



platform_data
  Platform specific data.



org.freedesktop.StatusIcon.Scroll
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    Scroll (
      IN delta i
    )



Called on mouse scroll while over the icon.
Delta will be `-1` when a scroll down event happens
and `+1` for a scroll up event.



delta
  


