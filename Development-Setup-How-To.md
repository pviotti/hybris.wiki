This document will guide you through each step required for having Hybris code set up for compiling and running it within Eclipse.


## Development tools

Hybris is developed in [Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html) 8 using [Eclipse](http://www.eclipse.org/) IDE.  
We used [Maven](https://maven.apache.org/) 3 as building tool and [Git](http://git-scm.com/) 1.8 for source version control.  
Provided that you have installed all the tools mentioned above, you'll may still want to use the following Eclipse plugins: [Egit][2] and [m2e][3]. (NB: m2e is included in the Eclipse IDE for Java Developers package for versions equal or greater than 3.7 (Indigo))

For installing them:

 * on Eclipse EE: menu ```Help``` -> ```Eclipse Marketplace```
 * on Eclipse Standard: ```Help``` -> ```Install New Software...```


## Getting the code

After having downloaded and installed the tools and Eclipse plugins listed above, import the project by downloading the code from the git repository hosted by BitBucket:

 1. ```File``` menu -> ```Import...``` -> ```Projects from git```
 2. at the end of the wizard choose ```Import as a general project```
 3. right click on the project -> ```Configure``` -> ```Convert to Maven project```


## ZooKeeper

Although having ZooKeeper running is not required by the unit tests included in the source code (thanks to the [Apache Curator Test Server](http://curator.incubator.apache.org/utilities.html)), at some point you'll want having it installed on your machine anyway.  
To do so, you have to download the ZooKeeper distribution from [its website](http://zookeeper.apache.org/releases.html) and follow [this](http://zookeeper.apache.org/doc/trunk/zookeeperStarted.html) brief tutorial to set a basic configuration and start it locally.   

Alternately, [Consul](https://www.consul.io/) is also supported as metadata store.


## Configuration setup

At this point you'll may want to set up Hybris configuration according to your likings, so let's see which are the two configuration files:

 * ``hybris.properties``: includes the main Hybris settings
 * ``accounts.properties``: includes the cloud storage accounts credentials and configurations

In particular, as a first step, in ``hybris.properties`` you'd need to fill the ``hybris.mds.address`` setting with the address of the Zookeeper server you've just started (e.g. "localhost:2181").  
After that, you will need to fill the details about each of yours cloud storage accounts in ``accounts.properties``, namely the access key (``hybris.kvs.drivers.<account id>.akey``) and the secret key (``hybris.kvs.drivers.<account id>.skey``) for each of them.  
**NB**: the ``hybris.t`` parameter in ``hybris.properties`` sets the maximum number of tolerated failing clouds; so if you set it to 1, than you will need at least ``2t+1``, thus 3 cloud accounts to run Hybris.  
Otherwise, for test sake, you may just want to use the *transient* fake in-memory key-value store instead, as in ``accounts-test.properties``. In this case change the ``hybris.kvs.accountsfile`` property of ``hybris.properties`` to "accounts-test.properties".


## Running the test CLI

Hopefully, at this point you should have a compiling copy of Hybris code along with your desired configuration.  
To try Hybris run the simple command line interface testing client contained in ``fr.eurecom.hybris.test.HybrisTestCli``.  
With this client you'll be able to issue few commands that will let you store, delete, retrieve and list data on Hybris.

## Erasure coding support

Erasure coding support is provided thanks to the [jerasure](http://web.eecs.utk.edu/~plank/plank/papers/CS-08-627.html) library and its [JNI bindings](https://github.com/jvandertil/Jerasure).  
In the erasure coding parlance, *k* devices (clouds) are used for storing data blocks, while *m* are used instead for coding information. The original data is reconstructed using any *k* of the *(k+m)* stored blocks, so *m* devices (clouds) are allowed to fail. The size of the block stored in each cloud is about the original size divided by *k*.  
*k* and *m* can be set respectively as ``hybris.erasurecoding.k`` and ``hybris.f``.  
To run Hybris with erasure coding support you should set as ``true`` the ``hybris.erasurecoding`` property and make sure that the jerasure library is compiled and linked to the project. For compiling the jerasure library shipped with Hybris just issue ``make`` from command line on the project root. For linking it to the project you must do one of the following:
 * set ``LD_LIBRARY_PATH=/path/to/jerasure/native/libs/`` (In Eclipse: ``Run Configuration..`` -> ``Environment`` tab)
 * or install both libraries (jerasure and jerasure.jni) into standard libs directories.


## Git and Maven guides

Some useful links for getting started with Git and Maven:

 * Git guides: [starting guide][4], [Git vs SVN][5], [cheatsheet][6], [official docs][7]
 * Maven guides: [starting guide][8], [introduction][9], [tutorials][10], [repository search engine][11]
 * Egit plugin guides: [guide 1][12], [guide 2][13]

 [2]: http://www.eclipse.org/egit/              "Egit Eclipse plugin"
 [3]: http://eclipse.org/m2e/                   "m2e Eclipse plugin"
 [4]: http://rogerdudler.github.com/git-guide/  "Git starting guide"
 [5]: http://git.or.cz/course/svn.html          "Git vs SVN crash course"
 [6]: http://ndpsoftware.com/git-cheatsheet.html    "Git cheatsheet"
 [7]: http://git-scm.com/documentation          "Git Official docs"
 [8]: http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html "Maven starting guide"
 [9]: http://maven.apache.org/guides/getting-started/index.html "Maven Introduction"
 [10]: http://www.mkyong.com/tutorials/maven-tutorials/ "Maven Tutorials"
 [11]: http://mvnrepository.com/                "Maven repository search engine"
 [12]: http://wiki.eclipse.org/EGit/User_Guide  "Egit guide 1"
 [13]: http://www.vogella.com/articles/EGit/article.html  "Egit guide 2"