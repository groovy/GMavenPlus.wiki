##Choosing How to Build Your Groovy Project##
At present, there are three main options out there.  Here's some pointers to help you choose what's right for your project.
###[groovyc](http://groovy.codehaus.org/The+groovyc+Ant+Task)###
**Pros**

* More configurable than the other two options (duh, it's Ant)
* You can use pretty much the same setup from your Ant projects in Maven [via the AntRun plugin](http://groovy.codehaus.org/Compiling+With+Maven2)
* Allows generation of API docs without stubs

**Cons**

* It's Ant, so there's more configuration and less convention than either of the Maven options (which may or may not be what you want)
* Doesn't support execution of Groovy scripts within pom

###[GMaven](http://docs.codehaus.org/display/GMAVEN/Home)###
**Pros**

* Tighter integration with Maven paradigm than groovyc

**Cons**

* Hasn't been updated in some time
* Doesn't allow generation of API docs without stubs
* Doesn't let you specify version of Groovy to use for actions

###[GMavenPlus](http://github.com/keeganwitt/GMavenPlus)###
**Pros**

* Allows generation of API docs without stubs
* Sourcecode is simpler than GMaven so it's easier to figure out where something is breaking if you need to 

**Cons**

* It's young, so it's possible there's problems that haven't been discovered yet

###[Groovy Eclipse Compiler for Maven](http://groovy.codehaus.org/Groovy-Eclipse+compiler+plugin+for+Maven)###
**Pros**

* Allows generation of API docs without stubs
* Tight integration with Eclipse

**Cons**

* Doesn't let you specify version of Groovy to use for actions
* Doesn't support API docs generation
* Doesn't support execution of Groovy scripts within pom