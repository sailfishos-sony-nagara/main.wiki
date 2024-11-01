# AOSP 13 state

Current tests are performed on device which was upgraded before to Android 14 Sony Stock. So, some of the errors could stem from that.

- It is possible to build AOSP 13 using instructions from Sony developer pages cleanly. This is a state at Oct 31 2024

- ADB shell is available early during a boot. As soon as Android logo is on, it is possible to grab the logcat and adb shell into device

## Current bugs

### android.hardware.health crash

This is not reported, will look into it when new AOSP 14 will be available as I would prefer to have Android 14 Stock before flashing AOSP13.

During the boot of unpatched tree, you may get stuck on Android logo. For me it was caused by 

```
01-01 00:07:30.943     0     0 E init    : Control message: Could not find 'android.hardware.health@2.0::IHealth/default' for ctl.interface_start from pid: 478 (/system/bin/hwservicemanager)
01-01 00:07:30.975  5555  5555 W HidlServiceManagement: Waited one second for android.hardware.health@2.0::IHealth/default
01-01 00:07:30.976   478   478 I hwservicemanager: Since android.hardware.health@2.0::IHealth/default is not registered, trying to start it as a lazy HAL.
01-01 00:07:30.976  5555  5555 I HidlServiceManagement: getService: Trying again for android.hardware.health@2.0::IHealth/default...
01-01 00:07:30.977   478  5839 W libc    : Unable to set property "ctl.interface_start" to "android.hardware.health@2.0::IHealth/default": error code: 0x20
01-01 00:07:30.977   478  5839 I hwservicemanager: Tried to start android.hardware.health@2.0::IHealth/default as a lazy service, but was unable to. Usually this happens when a service is not installed, but if the service is intended to be used as a lazy service, then it may be configured incorrectly.
01-01 00:07:30.978     0     0 E init    : Control message: Could not find 'android.hardware.health@2.0::IHealth/default' for ctl.interface_start from pid: 478 (/system/bin/hwservicemanager)
01-01 00:07:31.341     0     0 I init    : starting service 'health-hal-2-1'...
01-01 00:07:31.349     0     0 W healthd : batteryCapacityLevelPath not found
01-01 00:07:31.348  5840  5840 E libc++abi: terminating with uncaught exception of type St16invalid_argument: stoi: no conversion
01-01 00:07:31.348  5840  5840 F libc    : Fatal signal 6 (SIGABRT), code -1 (SI_QUEUE) in tid 5840 (android.hardwar), pid 5840 (android.hardwar)
```

This can be fixed by patching `device/sony/common`

```diff
diff --git a/hardware/health/CycleCountBackupRestore.cpp b/hardware/health/CycleCountBackupRestore.cpp
index 2207f60..7dad17f 100644
--- a/hardware/health/CycleCountBackupRestore.cpp
+++ b/hardware/health/CycleCountBackupRestore.cpp
@@ -86,12 +86,15 @@ void CycleCountBackupRestore::Read(const std::string &path, int &cycles) {
     buffer = ::android::base::Trim(buffer);
     try {
         cycles = std::stoi(buffer);
-    } catch (std::out_of_range &e) {
+    } catch (const std::out_of_range &e) {
         LOG(WARNING) << "Battery cycle count in persist storage file is out of bounds: " << path;
         return;
-    } catch (std::invalid_argument &e) {
+    } catch (const std::invalid_argument &e) {
         LOG(WARNING) << "Data format is wrong in persist storage file: " << path;
         return;
+    } catch (...) {
+        LOG(WARNING) << "Unknown exception when reading persist storage file: " << path;
+        return;
     }
     LOG(VERBOSE) << "Read " << cycles << " battery cycles from " << path;
 }
```

### Fingerprint reader

FPC does not work. This is a known bug and described at https://github.com/sonyxperiadev/bug_tracker/issues/796

As FPC is attempted to start very frequently, it heats up the device fast. To disable, patch `vendor/oss/fingerprint`:

```diff
diff --git a/android.hardware.biometrics.fingerprint@2.1-service.sony.rc b/android.hardware.biometrics.fingerprint@2.1-service.sony.rc
index 1669dd1..075d1fd 100644
--- a/android.hardware.biometrics.fingerprint@2.1-service.sony.rc
+++ b/android.hardware.biometrics.fingerprint@2.1-service.sony.rc
@@ -1,7 +1,7 @@
-service fps_hal /vendor/bin/hw/android.hardware.biometrics.fingerprint@2.1-service.sony
-    # "class hal" causes a race condition on some devices due to files created
-    # in /data. As a workaround, postpone startup until later in boot once
-    # /data is mounted.
-    class late_start
-    user system
-    group system input uhid
+#service fps_hal /vendor/bin/hw/android.hardware.biometrics.fingerprint@2.1-service.sony
+#    # "class hal" causes a race condition on some devices due to files created
+#    # in /data. As a workaround, postpone startup until later in boot once
+#    # /data is mounted.
+#    class late_start
+#    user system
+#    group system input uhid
```

There maybe a better solution, I haven't looked for it.

### WIFI connection leads to crash

Not reported yet, waiting for AOSP14. If connected to WIFI, device reboots.

### No GSM

https://github.com/sonyxperiadev/bug_tracker/issues/847

### No camera

https://github.com/sonyxperiadev/bug_tracker/issues/847
