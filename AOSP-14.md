At this moment, building AOSP 14 requires some patches. But you can get to booting AOSP14. This is based on https://github.com/sonyxperiadev/bug_tracker/issues/848#issuecomment-2452872921

* Use android-14_r67 branch. That means `repo init` as well as local_manifests have to be on that branch

* As usual: `repo sync -c -j8 && ./repo_update.sh` . Make sure that all is synced and and checked out

* Apply the following patches (easiest is to add new remote in corresponding git repos and checkout the remote branches accordingly):
  * `device/sony/common/`: https://github.com/sonyxperiadev/device-sony-common/pull/927
  * `At this moment, building AOSP 14 requires some patches. But you can get to booting AOSP14.

* Use android-14_r67 branch. That means `repo init` as well as local_manifests have to be on that branch

* As usual: `repo sync -c -j8 && ./repo_update.sh` . Make sure that all is synced and and checked out

* Apply the following patches (easiest is to add new remote in corresponding git repos and checkout the remote branches accordingly):
  * `device/sony/common/`: https://github.com/sonyxperiadev/device-sony-common/pull/927
  * `vendor/oss/timekeep`: https://github.com/sonyxperiadev/timekeep/pull/29
  * `device/sony/nagara`: https://github.com/sonyxperiadev/device-sony-nagara/pull/25

* Avoid starting FPC (`vendor/oss/fingerprint`):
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

* Patch `device/sony/common/hardware/health`:
```diff
diff --git a/hardware/health/CycleCountBackupRestore.cpp b/hardware/health/CycleCountBackupRestore.cpp
index 2207f60..cd305c6 100644
--- a/hardware/health/CycleCountBackupRestore.cpp
+++ b/hardware/health/CycleCountBackupRestore.cpp
@@ -92,6 +92,9 @@ void CycleCountBackupRestore::Read(const std::string &path, int &cycles) {
     } catch (std::invalid_argument &e) {
         LOG(WARNING) << "Data format is wrong in persist storage file: " << path;
         return;
+    } catch (...) {
+        LOG(WARNING) << "Data format is wrong in persist storage file and exception sneaked through: " << path;
+        return;
     }
     LOG(VERBOSE) << "Read " << cycles << " battery cycles from " << path;
 }
```

* At this stage you can start building

* While building, patch SW binaries (BLOBS):
```bash
mkdir blobs
simg2img aosp-14/SW_binaries.img aosp-14/SW_binaries.raw
sudo mount -o loop aosp-14/SW_binaries.raw blobs
sudo -i 
## as root
# cd blobs/bin/hw/
# patchelf --add-needed android.hardware.security.rkp-V3-ndk.so android.hardware.security.keymint-service-qti
# exit root
sudo umount blobs
img2simg aosp-14/SW_binaries.raw aosp-14/SW_binaries.patched.img
```

* Flash patched SW binaries and, when AOSP14 is ready, its images as usual

* Wipe data

Now it should boot into AOSP14.

Issue to follow: https://github.com/sonyxperiadev/bug_tracker/issues/848