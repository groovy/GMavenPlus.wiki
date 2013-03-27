##Choosing How to Build Your Groovy Project##
At present, there are five main options out there.  Here's some pointers to help you choose what's right for your project.


###[groovyc](http://groovy.codehaus.org/The+groovyc+Ant+Task)###

**Pros**

* Maintained by Groovy team, updated at the same time as Groovy releases
* Available for all Groovy versions
* You can use pretty much the same setup from your Ant projects in Maven [via the AntRun Plugin](http://groovy.codehaus.org/Compiling+With+Maven2)
* Allows generation of API docs without stubs
* Allows Groovy configuration options to be passed to the compiler
* Lets you specify the version of Groovy to use for actions
* Allows Groovy configuration options to be passed to the compiler

**Cons**

* It's Ant, so there's more configuration and less convention than either of the Maven options (which may or may not be what you want)
* Uses stubs for mixed compilation
* If you're using the AntRun plugin on a mixed Groovy/Java project, you'll need to have javac handle you Java instead of the Maven Compiler Plugin


###[GMaven](http://docs.codehaus.org/display/GMAVEN/Home)###
**Pros**

* Supports all Groovy versions
* Tighter integration with Maven paradigm than groovyc
* Allows Groovy configuration options to be passed to the compiler
* Has been around longer than GMavenPlus, and works well enough for most people
* Supports execution of Groovy scripts within pom
* Allows Groovy configuration options to be passed to the compiler
* You can run Groovy [tools](http://docs.codehaus.org/display/GMAVEN/Running+Groovy+Tools) without any additional installation or configuration

**Cons**

* Hasn't been updated in some time
* Doesn't support invokedynamic
* Doesn't allow generation of API docs without stubs
* Doesn't let you specify the version of Groovy to use for actions
* Uses stubs for mixed compilation
* Not a [standard compiler plugin](http://maven.apache.org/plugins/maven-compiler-plugin/non-javac-compilers.html)


###[GMavenPlus](http://github.com/keeganwitt/GMavenPlus)###
**Pros**

* Tighter integration with Maven paradigm than groovyc
* Supports invokedynamic
* Allows generation of API docs without stubs
* Source code is simpler than GMaven so it's easier to figure out where something is breaking if you need to 
* Lets you specify the version of Groovy to use for actions (including 1.8+)
* Allows Groovy configuration options to be passed to the compiler
* Supports execution of Groovy scripts within pom
* Allows Groovy configuration options to be passed to the compiler

**Cons**

* It's young, so it's possible there's problems that haven't been discovered yet
* Uses stubs for mixed compilation
* Doesn't support versions of Groovy older than 1.5
* Not a [standard compiler plugin](http://maven.apache.org/plugins/maven-compiler-plugin/non-javac-compilers.html)


###[Groovy Eclipse Compiler for Maven](http://groovy.codehaus.org/Groovy-Eclipse+compiler+plugin+for+Maven)###
**Pros**

* Supports invokedynamic
* Doesn't use stubs for mixed compilation
* Tight integration with Eclipse
* Is a [standard compiler plugin](http://maven.apache.org/plugins/maven-compiler-plugin/non-javac-compilers.html)

**Cons**

* Doesn't let you specify version of Groovy to use for actions
* Doesn't support API docs generation
* Doesn't support execution of Groovy scripts within pom
* Doesn't allow Groovy configuration options to be passed to the compiler
* Cannot choose between Eclipse compiler and standard Java compiler
* Sometimes lags a bit behind new Groovy releases
* Doesn't support versions of Groovy older than 1.7


###[Buildr](http://buildr.apache.org/rdoc/classes/Buildr/Groovy/Groovyc.html)###
TODO


###[Gradle](http://www.gradle.org/)###
TODO


##A Special Thanks##
While on the topic of other build tools, I'd like to extend a special thanks to the authors of the GMaven and groovyc projects.  Your work greatly increased my understanding of the Groovy tools classes and saved me loads of time.  Thank you.