# Fix Steps
Just cd into the android root directory and copy & paste the following commands as followed:

0. Clone it
```bash
git clone https://github.com/pure-soul-kk/new_rbe_fix tutorial
```

1. Remove any shell-level `RBE_DIR` override so the tree can choose its own
   client:

```bash
unset RBE_DIR
```

2. Build a patched reclient bundle for the tree:

```bash
bash tutorial/scripts/build_patched_reclient.sh .
```

3. Point the tree defaults at the patched bundle:

```bash
patch -p1 < tutorial/patches/android-rbe-buildbuddyfix-defaults.patch
```

4. (Android 17+ / Siso default) Pass `RBE_remote_headers` (such as `x-buildbuddy-api-key=...`) to `siso` / `siso proxy` via a generated `SISO_CREDENTIAL_HELPER`:

```bash
patch -p1 < tutorial/patches/android-siso-remote-headers.patch
```

5. (Android 17+ / Siso + BuildBuddy) Retry missing-input `FailedPrecondition` (`Digest ... not found`) once and rewrite persistent missing-input errors to `NotFound` for local fallback, and map `java16` pool to `default` when remote headers are used:

```bash
patch -p1 < tutorial/patches/android-siso-buildbuddy-guard.patch
```

6. Disable `USE_CCACHE` when building with RBE (otherwise `build/soong/cc/builder.go` disables remote execution for C/C++ compiles):

```bash
unset USE_CCACHE
```

7. Start your build :D
