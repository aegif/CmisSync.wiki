## Port to Linux

CmisSync works more or less on Linux, but there are things to do:
- Fix the settings UI
- Create packages for Debian and Red Hat, and scripts to create these packages
- Apply for inclusion in mainstream distributions, for instance for Ubuntu by creating a PPA or similar

---

## Read-only mode

Modify the sync algorithm to include a read-only mode.
Useful for cases where you don't need to modify documents, but just have a local copy of them.