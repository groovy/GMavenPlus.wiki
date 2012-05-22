##Choosing How to Build Your Groovy Project##
At present, there are five main options out there.  Here's some pointers to help you choose what's right for your project.


###[groovyc](http://groovy.codehaus.org/The+groovyc+Ant+Task)###

**Pros**

* More configurable than the other two options (duh, it's Ant)
* You can use pretty much the same setup from your Ant projects in Maven [via the AntRun Plugin](http://groovy.codehaus.org/Compiling+With+Maven2)
* Allows generation of API docs without stubs
* Allows Groovy configuration options to be passed to the compiler
* Lets you specify the version of Groovy to use for actions
* Uses standard classes from [org.codehaus.groovy.tools](http://svn.codehaus.org/groovy/trunk/groovy/groovy-core/src/main/org/codehaus/groovy/tools/)
* Allows Groovy configuration options to be passed to the compiler

**Cons**

* It's Ant, so there's more configuration and less convention than either of the Maven options (which may or may not be what you want)
* Uses stubs for mixed compilation
* If you're using the AntRun plugin on a mixed Groovy/Java project, you'll need to have javac handle you Java instead of the Maven Compiler Plugin


###[GMaven](http://docs.codehaus.org/display/GMAVEN/Home)###
**Pros**

* Tighter integration with Maven paradigm than groovyc
* Allows Groovy configuration options to be passed to the compiler
* Has been around longer than GMavenPlus, and works well enough for most people
* Uses standard classes from [org.codehaus.groovy.tools](http://svn.codehaus.org/groovy/trunk/groovy/groovy-core/src/main/org/codehaus/groovy/tools/)
* Supports execution of Groovy scripts within pom
* Allows Groovy configuration options to be passed to the compiler

**Cons**

* Hasn't been updated in some time
* Doesn't allow generation of API docs without stubs
* Doesn't let you specify the version of Groovy to use for actions
* Uses stubs for mixed compilation


###[GMavenPlus](http://github.com/keeganwitt/GMavenPlus)###
**Pros**

* Tighter integration with Maven paradigm than groovyc
* Allows generation of API docs without stubs
* Source code is simpler than GMaven so it's easier to figure out where something is breaking if you need to 
* Lets you specify the version of Groovy to use for actions (including 1.8+)
* Allows Groovy configuration options to be passed to the compiler
* Supports execution of Groovy scripts within pom
* Uses standard classes from [org.codehaus.groovy.tools](http://svn.codehaus.org/groovy/trunk/groovy/groovy-core/src/main/org/codehaus/groovy/tools/)
* Allows Groovy configuration options to be passed to the compiler

**Cons**

* It's young, so it's possible there's problems that haven't been discovered yet
* Uses stubs for mixed compilation


###[Groovy Eclipse Compiler for Maven](http://groovy.codehaus.org/Groovy-Eclipse+compiler+plugin+for+Maven)###
**Pros**

* Doesn't use stubs for mixed compilation
* Tight integration with Eclipse

**Cons**

* Doesn't let you specify version of Groovy to use for actions
* Doesn't support API docs generation
* Doesn't use standard classes from [org.codehaus.groovy.tools](http://svn.codehaus.org/groovy/trunk/groovy/groovy-core/src/main/org/codehaus/groovy/tools/)?
* Doesn't support execution of Groovy scripts within pom
* Doesn't allow Groovy configuration options to be passed to the compiler
* Cannot choose between Eclipse compiler and standard Java compiler (not sure if this matters though)


###[Buildr](http://buildr.apache.org/rdoc/classes/Buildr/Groovy/Groovyc.html)###
TODO


###[Gradle](http://www.gradle.org/)###
TODO


##A Special Thanks##
While on the topic of other build tools, I'd like to extend a special thanks to the authors of the GMaven and groovyc projects.  Your work greatly increased my understanding of the Groovy tools classes and saved me loads of time.  Thank you.