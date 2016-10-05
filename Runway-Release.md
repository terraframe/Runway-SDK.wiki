 This document describes how to perform a Runway release.

1. Run [mvn license:check] on your geoprism root project. If the job errors out, you can use [mvn license:format] to automatically add license headers to files that need them.
2. Commit all changes to dev. Make sure that UeberTestSuite works on the CI box.
3. Merge into master
4. Perform a maven release:
  1. Read this documentation if you get lost (https://maven.apache.org/guides/mini/guide-releasing.html)
  2. Open a terminal (It didn't work for me in eclipse)
  3. Run this maven command: [mvn release:prepare] This command will automatically commit to github the new release, tag it, and then commit again the next SNAPSHOT version of runway.
  4. You can verify the integrity of the release poms by viewing the generated files
  5. Run this maven command: [mvn release:perform -Darguments="-Dmaven.javadoc.skip=true -Dmaven.site.skip=true"] This command will release new jars/wars to nexus.
5. Update any references in dependent projects. (like geoprism)