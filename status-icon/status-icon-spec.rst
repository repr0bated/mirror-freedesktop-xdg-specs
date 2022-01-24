Status Icon Spec
================

Introduction
------------

This spec describes a way for applications to export a status icon
and an associated menu.

Basic design goals and consideration:

This spec aims to be an evolution of the org.kde.StatusNotifier spec with a focus on simplicity and sandbox-friendly design.
The goal is to provide a small interface for applications to *request* (at the users permission) a small icon be displayed
on the host that the user can interact with.

How this is used:

1. Application creates a dbus object implementing the org.freedesktop.StatusIcon interface and exports it.
2. Application watches for the bus name org.freedesktop.portal.StatusIconService
3. Whenever it appears it subscribes to the StatusIconRegistrationChanged signal
4. It calls RegisterStatusIcon()
5. Based on the StatusIconRegistrationChanged changes, and the bus name disappearing, the application will always
   be up to date on the visibility of the status icon

**THIS IS A DRAFT!**

Notable differences from the org.kde.StatusNotifier specs:

- WindowId has been removed. This was an X11 detail.
- IconThemePath has been removed. Filesystem paths aren't useful for sandboxed applications.
- All New*() signals have been removed. org.freedesktop.DBus.Properties handles property change notifications.
- Status was removed. Either the application wants a status icon or it removes it.
- Activate removes x,y arguments, adds timestamp and generic metadata.
- SecondaryActivate was removed.
- All Attention properties removed: This has no distinction and you can change the normal Icon at any time.
- ToolTip was simplified to text only.
- Scroll removes orientation argument: Horizontal scrolling isn't commonly handled or supported. And clarifies delta behavior.
- ContextMenu method is removed: This only makes sense on X11.
- Menu property changed to org.gtk.Menus: This is more simple than DBusMenu.
- No well known dbus names are recommended for exporting your status icon. This means it works in a sandbox.

  The ``org.kde.StatusNotifierItem-PID-ID`` naming was broken on multiple levels:

  - PID's are useless in pid-namespaced sandboxes

    Real world apps are broken here, they all try to own the PID ``2`` because they are all the same in every sandbox

  - Bus name ownership is explicitly forbidden unless a permission is granted to the flatpak

    Even worse ``org.kde.StatusNotifierItem-PID-ID`` is not namespaced so you must grant ownership permissions to all of ``org.kde.*`` for it to work in flatpak.
    This means *all* KDE flatpaks can pretend to be *any* KDE service. All security is currently lost.

- The watchers bus name is hardcoded to be ``org.kde.StatusNotifierWatcher``. DBus talk permissions are forbidden to this namespace unless explicitly granted.
- All visibility tracking is kept to one StatusIconRegistrationChanged signal.
- IconName and IconPixmap is now a single Icon property in serialized variant format that allows for setting icon by name(s) or by bytes of data. Matches org.freedesktop.portal.Notification.
- OverlayIcon was removed. The application is in a better position to send the exact icon it wants rather than having many host implementations handle this.
- Add IconPreferences to the service so applications can ahead of time know what icon data to send.
- Remove ItemIsMenu. You can return an empty string to indicate no object.
- Changed Category to an enum, as general DBus documentation recommends.


D-Bus API Reference
-------------------

.. include:: gen/xdg-org.freedesktop.StatusIcon.rst

.. include:: gen/xdg-org.freedesktop.portal.StatusIconService.rst
