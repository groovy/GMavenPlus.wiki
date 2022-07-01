New releases are synced to [Maven Central](https://search.maven.org/). If you need to get a new release before it's been synced, you can get it from the repository it's been published to ([Sonatype OSSRH](https://oss.sonatype.org/)). Sonatype also hosts snapshot releases. Below is the configuration for these respositories


```xml
<repositories>
  <repository>
    <id>sonatype-oss-snapshots</id>
    <url>https://oss.sonatype.org/content/repositories/snapshots</url>
    <releases>
      <enabled>false</enabled>
    </releases>
    <snapshots>
      <enabled>true</enabled>
      <updatePolicy>always</updatePolicy>
      <checksumPolicy>warn</checksumPolicy>
    </snapshots>
  </repository>
  <repository>
    <id>sonatype-oss-releases</id>
    <url>https://oss.sonatype.org/content/repositories/releases</url>
    <releases>
      <enabled>true</enabled>
    </releases>
    <snapshots>
      <enabled>false</enabled>
    </snapshots>
  </repository>
<repositories>
```