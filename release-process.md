Release Process
---

### Set the Java version - 11+

    export JAVA_HOME=/Library/Java/JavaVirtualMachines/amazon-corretto-11.jdk/Contents/Home/

### Verify the Codebase

    git pull
    mvn clean install
    mvn javadoc:javadoc

### Change Version for Release

    mvn versions:set -DnewVersion=5.4.0
    git add .
    git commit -m "version set to 5.4.0 for release"
    git push

### Trigger GitHub Release Action

```
git tag v5.4.0
git push origin v5.4.0
```

> _**Note:** Check https://status.maven.org/ before triggering the release! There could be a **maintenance** going on during the build, if that's the case, usually the `Publish packages to Maven Central` step will fail with **405 Not Allowed**._

### Create Branch

GitHub:

> https://github.com/eclipse/dirigible/

### Build Release

GitHub Actions:

> https://github.com/eclipse/dirigible/actions

### Update Downloads

#### Working Directory

    cd ~/data/work/releases/dirigible/
    mkdir <branch> (e.g. 5.4.0)
    cd <branch>



#### Reset to Branch

    git clone -b <branch> https://github.com/eclipse/dirigible.git
    cd dirigible

#### Local Build (JDK 11+)

    mvn clean install -P release

#### Prepare for Upload

> **release-tag** should be named as follows: 

> **R-major.minor.micro-datetime** e.g. _R-5.7.0-202101311021_


    mkdir ~/data/work/upload/<release-tag>/
    mkdir ~/data/work/upload/<release-tag>/tomcat/
    mkdir ~/data/work/upload/<release-tag>/tomcat/desktop-all
    cp releng/desktop-all/target/ROOT.war ~/data/work/upload/<release-tag>/tomcat/desktop-all
    mkdir ~/data/work/upload/<release-tag>/tomcat/server-all
    cp releng/server-all/target/ROOT.war ~/data/work/upload/<release-tag>/tomcat/server-all
    mkdir ~/data/work/upload/<release-tag>/tomcat/server-runtime
    cp releng/server-runtime/target/ROOT.war ~/data/work/upload/<release-tag>/tomcat/server-runtime

    cd ~/data/work/upload/<release-tag>

    zip <release-tag>-desktop-all.zip tomcat/desktop-all/ROOT.war
    zip <release-tag>-server-all.zip tomcat/server-all/ROOT.war
    zip <release-tag>-server-runtime.zip tomcat/server-runtime/ROOT.war

---

### Validate Trial

> http://trial.dirigible.io

---

### Upload to Maven Central (JDK 11+)

    cd ~/data/work/releases/dirigible/<branch>/dirigible
    mvn javadoc:jar
    mvn deploy -P release -DskipTests

> https://oss.sonatype.org/#nexus-search;quick~dirigible
  
* Close
* Release

---

### Publish Release

#### Create the Release Notes

> https://github.com/dirigible-io/dirigible-io.github.io/tree/master/_posts/releases

---

#### Draft the Release

> https://github.com/eclipse/dirigible/releases

---

### Change Version for Development

    git checkout master
    mvn versions:set -DnewVersion=5.5.0-SNAPSHOT
    mvn clean install
    git add .
    git commit -m "version set to 5.5.0-SNAPSHOT for development"
    git push

---


### Advertising

#### Notify community via e-mail

>  Send e-mail to dirigible-dev@eclipse.org by template:

    Hi All,

    The major/minor/micro version <release version, e.g. 5.7.0> has been released [1] as Type A, ready for download [2] and as Maven dependences [3].

    The branch 'master' has been set to <next release version, e.g. 5.8.0>-SNAPSHOT for development.

    Regards,
    <sender name>

    [1] https://www.dirigible.io/release/2021/01/31/news_new_release_5_7.html
    [2] http://download.dirigible.io
    [3] https://search.maven.org/#search%7Cga%7C1%7Corg.eclipse.dirigible



#### Share via social media

> https://twitter.com/dirigible_io

> https://news.ycombinator.com/

> https://www.facebook.com/dirigible.io/

> https://www.linkedin.com/groups/8413366/

---

### Celebration

# Beer
