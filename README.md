# runtime-java

A Cojudge runtime plugin: Eclipse Temurin JDK 25, so Java problems run and
are judged locally without Docker.

```bash
cojudge plugin install cojudge/runtime-java
cojudge plugin disable runtime-java   # back to Docker
```

The JDK itself is downloaded from Adoptium's GitHub releases at install time
(pinned version, sha256-verified); this repo only holds the manifest.
