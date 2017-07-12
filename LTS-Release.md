## Before making a release of e.g. `2017.06.0`:

    mvn release:branch -DbranchName=2017.06.0.x

You will be asked for a new SNAPSHOT version of the current (master) branch: `2017.07-SNAPSHOT`
After that you can push the changes of `master`and `2017.06.0.x` to GitHub if you ar satisfied with the changes. You can also still modify the commits with `git commit --amend`and change properties of the main `pom.xml` but do that before the push.

## Making the release

    mvn release:prepare -DautoVersionSubmodules=true -Darguments="-Djetty"

The `-Darguments="-Djetty"`is just an example to tell the [release plugin](http://maven.apache.org/maven-release/maven-release-plugin/prepare-mojo.html) which maven command line arguments are needed for the correct build. Answer some questions on the next version of development and fix any SNAPSHOT dependency that may still be in the `pom.xml`files.
During this phase all changes will be made to the local repository. If all went well:

    git push
    git push  --tags

These steps are required for the next step:

    mvn release:perform -Darguments="-Djetty"

## Making the release announcement

    cd target/checkout
    mvn -Prelease-profile changes:announcement-generate

This steps prepares the release announcement. Check the mail body:

    less target/announcement/announcement.vm

You can modify `src/changes/announcement.vm` and change the code name if you forgot it earlier and repeat the steps above, but if all looks ok, send it:

    mvn -Prelease-profile changes:announcement-mail
 
That's all!