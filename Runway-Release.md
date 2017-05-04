 This document describes how to perform a Runway release.

1. Run [mvn license:check] on your geoprism root project. If the job errors out, you can use [mvn license:format] to automatically add license headers to files that need them.
2. Commit all changes to dev. Make sure that UeberTestSuite works on the CI box.
3. Merge into master
4. Perform a maven release:
  1. Read this documentation if you get lost (https://maven.apache.org/guides/mini/guide-releasing.html)
  2. Open a terminal (It didn't work for me in eclipse). Make sure you have maven and git installed and your git has permissions to push to the repo.
  3. Run this maven command: [mvn release:prepare] This command will automatically commit to github the new release, tag it, and then commit again the next SNAPSHOT version of runway.
  4. The defaults for release version and next development version usually are good, but the default for the SCM tag [geoprism-2.0.x] needs to be changed to [2.0.x]. 
  5. You can verify the integrity of the release poms by viewing the generated files
  6. If something goes wrong, the plugin may have already changed the versions in your poms. You can use a [mvn release:rollback] to change things back to normal.
  7. Run this maven command: [mvn release:perform -Darguments="-Dmaven.javadoc.skip=true -Dmaven.site.skip=true" -P package-deployable] This command will release new jars/wars to nexus.
5. Update any references in dependent projects. (like geoprism)
6. Merge master back into dev so that dev is using the correct development version.