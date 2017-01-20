Note: outdated information, see http://docs.openhab.org/index.html for installation of GUI's in openHAB2

### HABmin2 installation for OpenHAB 2
For OpenHAB-2, download the _org.openhab.ui.habmin_ JAR file from either the
[releases folder](https://github.com/cdjackson/HABmin2/releases) or you can use the latest snapshot in the
the [working folder](https://github.com/cdjackson/HABmin2/tree/master/output) and place it in the ```addons``` folder.

**NOTE**. Currently HABmin2 supports a backward compatible mode for the OpenHAB1 ZWave binding. Therefore
  you must also install the OpenHAB1 zwave JAR into the ```addons``` folder. As soon as a OpenHAB2 ZWave binding is available, this dependency will be removed.

Then open your browser at http://openhab server/habmin/index.html or follow the link from the OpenHAB dashboard.

**NOTE**. Downloading binaries off Github can be problematic - they are often truncated. To avoid this, click on the _RAW_ link when you select the file you want to download. If HABmin fails to run, check the file size is correct.