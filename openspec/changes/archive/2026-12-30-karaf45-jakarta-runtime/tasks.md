## Tasks for judo-meta-jsl

Part of feature: **karaf45-jakarta-runtime**

# judo-meta-jsl (rank 3)

Change `karaf45-jakarta-runtime`. Build and test on JDK 21.

The script alone is not enough here. Keep the other `javax` packages.

- [x] Run `python openspec/changes/karaf45-jakarta-runtime/convert-jakarta.py <module>` from the superproject, in a commit of its own (design D2, D3)
- [x] Add `commons-lang3` to `test-features.xml`: `commons-text` needs it, and until now a CXF feature installed it. Done with the feature `apache-commons-lang3`, its repository was already listed
- [x] Existing Pax Exam test passes on Karaf 4.5.1 (test-plan #TP-6)
- [x] The module build passes, with the command from the agent prompt

