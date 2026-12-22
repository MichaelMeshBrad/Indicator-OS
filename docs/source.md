# Source availability

The public repository currently contains documentation and release references, rather than the firmware implementation. The v1.1 release has two binary installation ZIPs. The automatically generated GitHub archives do not contain the complete firmware sources.

**Outstanding maintainer task:** publish the exact corresponding source for publicly distributed firmware builds, including v1.1 build `f9caad7` and earlier distributed versions, with the relevant license and notices.

Before publishing, recover the actual build tree, verify its provenance and match it to the released image. Include firmware code, upstream dependency revisions and changes, build configuration, toolchain version, scripts, relevant license texts, and reproducible build steps. Review for accidentally included credentials or personal files. Do not substitute an unrelated source snapshot.

After publishing, link the source and build instructions directly from each corresponding release. Add automated builds only once the source and toolchain are available.

See [LICENSE](../LICENSE) and [third-party notices](../THIRD_PARTY_NOTICES.md).
