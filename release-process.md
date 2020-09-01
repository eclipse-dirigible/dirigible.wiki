Release Process
---

### Set the Java version - 11+

    export JAVA_HOME=/Library/Java/JavaVirtualMachines/amazon-corretto-11.jdk/Contents/Home/

### Verify the Codebase

    git pull
    mvn clean install
    mvn javadoc:javadoc

### Change Version for Release

    mvn versions:set -DnewVersion=3.0.2
    git add .
    git commit -m "version set to 3.0.2 for release"
    git push

### Create Branch

> https://github.com/eclipse/dirigible/

### Build Release

> https://travis-ci.org/eclipse/dirigible

### Update Downloads

#### Working Directory

    cd ~/data/work/releases/dirigible/
    mkdir <branch> (e.g. 4.1.0)
    cd <branch>



#### Reset to Branch

    git clone -b <branch> https://github.com/eclipse/dirigible.git
    cd dirigible

#### Local Build (JDK 11+)

    mvn clean install

#### Prepare for Upload

    mkdir ~/data/work/upload/<branch-folder>/
    mkdir ~/data/work/upload/<branch-folder>/tomcat/
    mkdir ~/data/work/upload/<branch-folder>/tomcat/desktop-all
    cp releng/desktop-all/target/ROOT.war ~/data/work/upload/<branch-folder>/tomcat/desktop-all
    cp releng/desktop-all/target/dirigible-desktop-all-*.jar ~/data/work/upload/<branch-folder>/tomcat/desktop-all
    mkdir ~/data/work/upload/<branch-folder>/tomcat/server-all
    cp releng/server-all/target/ROOT.war ~/data/work/upload/<branch-folder>/tomcat/server-all
    mkdir ~/data/work/upload/<branch-folder>/tomcat/server-runtime
    cp releng/server-runtime/target/ROOT.war ~/data/work/upload/<branch-folder>/tomcat/server-runtime
    mkdir ~/data/work/upload/<branch-folder>/tomcat/server-database
    cp releng/server-database/target/ROOT.war ~/data/work/upload/<branch-folder>/tomcat/server-database
    mkdir ~/data/work/upload/<branch-folder>/tomcat/server-javascript
    cp releng/server-javascript/target/ROOT.war ~/data/work/upload/<branch-folder>/tomcat/server-javascript

#### Local Build (JDK 8)

    export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_172.jdk/Contents/Home
    mvn clean install -Djava.version=1.8 -DskipTests

#### Prepare for Upload

    mkdir ~/data/work/upload/<branch-folder>/tomcat/sap-all
    cp releng/sap-all/target/ROOT.war ~/data/work/upload/<branch-folder>/tomcat/sap-all
    mkdir ~/data/work/upload/<branch-folder>/tomcat/sap-cms
    cp releng/sap-cms/target/ROOT.war ~/data/work/upload/<branch-folder>/tomcat/sap-cms
    mkdir ~/data/work/upload/<branch-folder>/tomcat/sap-all-ephemeral
    cp releng/sap-all-ephemeral/target/ROOT.war ~/data/work/upload/<branch-folder>/tomcat/sap-all-ephemeral

#### Prepare Index for Upload

> update the correct release and artefacts paths [/eclipse/dirigible/wiki/release-index-source](/eclipse/dirigible/wiki/release-index-source)

#### Notes

> For releases <branch-folder> should be named as follows: 

    R-<major>.<minor>-<datetime tag> e.g. R-2.1-201510071717

> For milestones <branch-folder> should be named as follows: 

    M<date tag>-<time tag> e.g. M20151117-1717


### Remote Copy

    cd ~/data/work/upload/
    scp -r R-4.0-201911241404 ndelchev@build.eclipse.org:/downloads/dirigible/drops/

---

### Validate Trial

> http://trial.dirigible.io

---

### Upload to Maven Central (JDK 11+)

    export JAVA_HOME=/Library/Java/JavaVirtualMachines/amazon-corretto-11.jdk/Contents/Home/
    cd ~/data/work/releases/dirigible/<branch>/dirigible
    mvn clean install
    mvn javadoc:jar
    mvn deploy -P release -DskipTests

> https://oss.sonatype.org/#nexus-search;quick~dirigible
  
* Close
* Release

---

### Draft New Release

> https://github.com/eclipse/dirigible/releases

---

### Change Version for Development

    git checkout master
    mvn versions:set -DnewVersion=3.0.3-SNAPSHOT
    mvn clean install
    git add .
    git commit -m "version set to 3.0.3-SNAPSHOT for development"
    git push

---


### Advertising

#### Create News Article

> https://github.com/dirigible-io/dirigible-io.github.io/tree/master/_posts/news

#### Notify community via e-mail

>  Send e-mail to dirigible-dev@eclipse.org

#### Share via social media

> https://twitter.com/dirigible_io

> https://news.ycombinator.com/

> https://www.facebook.com/dirigible.io/

> https://www.linkedin.com/groups/8413366/

---

### Celebration

# Beer
