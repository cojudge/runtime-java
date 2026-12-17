# runtime-java

A Cojudge runtime plugin: Eclipse Temurin JDK 25, so Java problems run and
are judged locally without Docker.

```bash
cojudge plugin install cojudge/runtime-java
cojudge plugin disable runtime-java   # back to Docker
```

The JDK itself is downloaded at install time (pinned version,
sha256-verified); this repo only holds the manifest. Builds come from
Adoptium's GitHub releases, except Windows ARM, where Adoptium has no JDK 25:
that one is the Microsoft Build of OpenJDK (same 25.0.5.1 version).
