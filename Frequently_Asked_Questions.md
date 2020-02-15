#### Q: Is this repository (https://github.com/maven-nar/nar-maven-plugin) the official home of the NAR plugin?

**A:**
Yes. [@duns](https://github.com/duns), the original author, [donated the
plugin](http://mail-archives.apache.org/mod_mbox/maven-users/201210.mbox/%3C67C29597-AFA3-4562-96B6-921481793AA5%40gmail.com%3E)
(with [Sonatype's
approval](http://mail-archives.apache.org/mod_mbox/maven-users/201210.mbox/%3C4DFF8AA4-A2DC-440B-9A59-0D94C18E73D4@tesla.io%3E))
to the community, since he no longer has time to maintain it.

#### Q: Is the NAR project being actively maintained?

**A:**
Only a little. It was rather dormant until 2013, but a burst of community activity resurrected it. As of this writing, however, most of the people responsible for relaunching the project on GitHub have since stepped away from the project. There are still [a few people](https://github.com/maven-nar?tab=members) sporadically participating in the development, but no one is taking full ownership of the project anymore.

_We are actively seeking co-maintainers, as well as more people pledged to offer community support on GitHub and via the mailing list._

#### Q: Is the NAR project being actively developed?

**A:**
NAR is a volunteer project; no one is paid to work on it full time. So development is driven by community contributions. This means you! If there is a bug or feature you want addressed, we encourage you to [file a pull request](https://help.github.com/articles/using-pull-requests) with your patch. The maintainers are very happy to help you, if you take the first step.

The maintainers often write "patches welcome" in response to bug reports, a phrase which unfortunately has [grown to have negative connotations](http://www.xenoterracide.com/2010/05/dont-say-patches-welcome.html). But in the case of this project, we truly mean it! The reality is that none of the NAR maintainers have time to actively investigate bug reports or improve the codebase on our own. We do what we can to maintain the NAR project, but we are not experts on the codebase. It is no less time consuming for us to attempt bug-fixes than for any other member of the NAR community to do so. Which means that when we say "patches very welcome" we really do mean it. We need all the contributions we can get!

#### Q: How do I contribute?

See the [How to contribute](https://github.com/maven-nar/nar-maven-plugin/wiki/How-to-contribute) page!

#### Q: Why was the plugin renamed to `nar-maven-plugin`?

**A:**
To comply with the permitted usages of the Maven trademark. [According to the
Apache Project Management
Committee](http://markmail.org/search/?q=list%3Aorg.apache.maven.dev#query:list%3Aorg.apache.maven.dev+page:1+mid:cmqxvj6ddshmnzwr+state:results):
<blockquote>The pmc is permitting persons who develop plugins for maven to use
the mark maven in their plugin name provided the name and its usage meets
certain criteria, amongst which is the "___-maven-plugin" naming
scheme.</blockquote>
The NAR plugin was previously named `maven-nar-plugin` because it was slated
for adoption as an official Maven plugin, but that never happened. So the
`artifactId` has been changed to `nar-maven-plugin`. (The `groupId` also
changed from `org.apache.maven.plugins` to `com.github.maven-nar`.)

#### Q: Where is the official forum/list?

**A:**
The [maven-nar Google group](https://groups.google.com/group/maven-nar).

#### Q: Where is the official issue tracker?

**A:**
[GitHub Issues](https://github.com/maven-nar/nar-maven-plugin/issues). There
was a [category for NAR in the Sonatype
JIRA](https://issues.sonatype.org/browse/NAR), which was active until May 2013,
but it has apparently been deleted, so we unfortunately cannot migrate those
issues to GitHub. If you had filed an issue there which is still relevant to
the latest `master` branch, please file a new GitHub issue for it. Thanks!

#### Q: Where are the official releases? Are they deployed to Central?

**A:**
Yes, releases are [deployed to Sonatype's OSS repository](https://oss.sonatype.org/index.html#nexus-search;gav~com.github.maven-nar~nar-maven-plugin~~~). Version 3.0.0 was released on December 6th, 2013. Version 3.1.0 was released on June 7th, 2014. Maven Central mirrors the Sonatype OSS repository, [including the nar-maven-plugin](http://search.maven.org/#search|ga|1|g%3A%22com.github.maven-nar%22%20AND%20a%3A%22nar-maven-plugin%22).

#### Q: Is there a public Maven repository with release builds?

**A:**
Yes, stable releases are now available on Central!

    <plugin>
        <groupId>com.github.maven-nar</groupId>
        <artifactId>nar-maven-plugin</artifactId>
        <version>3.0.0</version>
    </plugin>

The source for 3.0.0 is [tagged on
GitHub](https://github.com/maven-nar/nar-maven-plugin/commits/nar-maven-plugin-3.0.0/).

#### Q: Where can I find a working example of how to configure the NAR plugin?

**A:**
See the [Working examples](https://github.com/maven-nar/nar-maven-plugin/wiki/Working-examples) page!

#### Q: How can I test the latest SNAPSHOTs?

**A:**
See [Testing the latest SNAPSHOTs](https://github.com/maven-nar/nar-maven-plugin/wiki/Testing#testing-the-latest-snapshots).

#### Q: How can I test a specific integration test?

**A:**
See [Running a specific integration test](https://github.com/maven-nar/nar-maven-plugin/wiki/Testing#running-a-specific-integration-test).

#### Q: How can I debug integration tests with, say, Eclipse?

**A:**
See [Debugging integration tests in an IDE](https://github.com/maven-nar/nar-maven-plugin/wiki/Testing#debugging-integration-tests-in-an-ide).

#### Q: Why does the `nar-package` goal run before the (general) `jar` goal

**A:**
The `nar-package` goal generates the `nar.properties` file which needs to be included in the general `jar` artifact.

#### Q: Why does the NAR plugin produce both a `jar` artifact and an attached `-noarch.nar` artifact. Could these two not be combined?

**A:**
The jar artifact contains only java classes and gets added to the classpath.
It needs no further processing. The `-noarch.nar` artifact contains include
files and needs to be unpacked to be useful for the native compilers. 
It does not need to be added to the classpath. Combining the two artifacts
would complicate matters.

#### Q: I use the NAR plugin to create a JNI type library. How do I load this library from my code?

**A:**
The JNI library is strictly connected to the corresponding java code in the
main artifact (jar file). Since the main artifact has a version number, we decided
that the JNI library should have the same version number. If you add the subtag
`<narSystemPackage>` to the `<library>` tag, the NAR plugin will generate a `NarSystem`
class for you which will load the library. Assuming you specified `com.mycompany.mypackage`
as `narSystemPackage`, then you need to add the following code to the class with the native
methods:

```java
import com.mycompany.mypackage.NarSystem

public class ... {

	...

	static {
		NarSystem.loadLibrary();
	}

	...

}
```

#### Q: How do I use the NAR plugin to create a JNI type library for multiple platforms (Windows, MacOSX and Linux)?

**A:**
First of all, you have to generate the platform-dependent attached artifacts from each platform, which will be called `.nar` files for convenience from here. Jenkins is highly recommended in this case. Secondly, [native-lib-loader](https://github.com/maven-nar/nar-maven-plugin/wiki/Native-Library-Loader) should be specified as a `<dependency>` in your `pom.xml` file. Additionally, you need to specify
[<narSystemPackage>](http://maven-nar.github.io/configuration.html#narSystemPackage) which will be used to load the native libraries. In this case, NAR plugin going to use native-lib-loader instead of `System.load()` function. Because the `native-lib-loader` will be used to unpack and load the native libraries from the given `.nar` files. This requires the `.nar` files to be in the class path so that native-lib-loader can find the appropriate native library.