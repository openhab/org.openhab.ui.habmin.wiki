HABmin2
=======

HABmin version2 - ultimately targeted toward [openHAB2](https://github.com/openhab/openhab2).

The goal of HABmin2 is to provide a modern, professional and portable user interface for openHAB,
providing both user and administrative functions (eg sitemaps for users, and configuration utilities
to aid setup). It is written in such a way that it can be compiled as a native application for mobile
devices using [Apache Cordova](http://cordova.apache.org/). This provides a portable application that
with a small amount of work should run as a native application on a diverse range of devices.

HABmin is intended as a complete GUI for the openHAB Home Automation system. It is in early and
[active development](https://github.com/cdjackson/HABmin2/blob/master/CHANGELOG.md), and as the
ultimate target is openHAB2, which is also being actively developed, features are varied.
In general, I'm focusing on features that I don't anticipate will change too much in OH2, or where
the changes on the server side will not greatly impact the client.


Features
========

* **Responsive**. Should work well on all devices. Of course some functions may be removed or be difficult to use on small devices (eg the graphical rule editor).
* **Theme-able**. Multiple themes are available - take your pick (currently 3 themes). If you want a different look, we're using [bootswatch](http://www.bootswatch.com) themes - vote for your favourite by [raising an issue](https://github.com/cdjackson/HABmin2/issues/new).
* **Charting**. Modern, fast charting of historical data.
* **Graphical rule editor**. No need to learn rule syntax.
* **International support**. Currently translated in English, Deutsch, Français. Add support for your language...
* Available as native app for **Android**.
