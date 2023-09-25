* [List of new java features from Java 9 to 21](https://advancedweb.hu/a-categorized-list-of-all-java-and-jvm-features-since-jdk-8-to-21/)

### Packaging java apps

* Hermetic Java https://cr.openjdk.org/~jiangli/hermetic_java.pdf

* Jib - https://github.com/GoogleContainerTools/jib - build containers without docker (for java)

### Misc

* [Java testing best practices](https://phauer.com/2019/modern-best-practices-testing-java/)

* [Creating command line apps with picocli and graalVM](https://www.infoq.com/articles/java-native-cli-graalvm-picocli/)

### Spring framework

* [QueryDSL](http://www.querydsl.com/)


### Other

* [Using Bytebuddy to generate java agents](http://mydailyjava.blogspot.com/2015/01/make-agents-not-frameworks.html)

### Testing

* [Approval Tests](https://github.com/approvals/ApprovalTests.Java)
  Testing framework that generates reference by running the test and recording the result

* [HTML unit for testing webapps](http://htmlunit.sourceforge.net/gettingStarted.html)

### Logging
* [Beautiful Logger](https://github.com/forax/beautiful_logger)


* [Dropwizard views](http://www.dropwizard.io/0.7.1/docs/manual/views.html)

* OQL - [visualvm heap dump query language tutorial](http://visualvm.java.net/oqlhelp.html)

  For example to find all strings containing liveCatalog:


    select {instance: s, content: s.toString()} from java.lang.String s
    where /liveCatalog/.test(s.toString())


  To get static fields of a class

    select heap.findClass("server.Backend").statics.pusher


  Count objects of specific class:

    select count(heap.objects("reports.model.EventWithHeader"))

  Get retained size of all objects of type

    select sum(heap.objects("reports.model.EventWithHeader"), function(it) { return rsizeof(it); })

* [Regular expression debugger](https://www.debuggex.com/)

### Java parsers

* [JPAL](https://github.com/arturbosch/JPAL)
* [Netflix rewrite](https://github.com/Netflix/rewrite)
* [INRIA Spoon source transformation](https://github.com/INRIA/spoon)
* [JavaSymbolSolver](https://github.com/javaparser/javasymbolsolver)
* [JavaParser](https://github.com/javaparser/javaparser)


* [Java compiler API](https://www.javacodegeeks.com/2015/09/java-compiler-api.html)
  * [Compiler overview](http://openjdk.java.net/groups/compiler/doc/compilation-overview/)
  * [Compiler Tree API](http://docs.oracle.com/javase/7/docs/jdk/api/javac/tree/index.html)
  * [JAVAC intro](http://openjdk.java.net/groups/compiler/doc/hhgtjavac/index.html#semantics)
  * [TreePathScanner - internal API](http://docs.oracle.com/javase/7/docs/jdk/api/javac/tree/com/sun/source/util/TreePathScanner.html)
  * [ElementScanner](https://docs.oracle.com/javase/7/docs/api/javax/lang/model/util/ElementScanner7.html)
  * [Example plugin](https://github.com/Godin/javac-plugin-example)

* [IntelliJ standalone parser](https://intellij-support.jetbrains.com/hc/en-us/community/posts/206755275-Create-standalone-parser-from-plugin-code?sort_by=votes)
  * [Standalone parser dependencies](https://intellij-support.jetbrains.com/hc/en-us/community/posts/205973424-Standalone-Parser-Dependencies)
  * [Standalone parser symbol resolution](http://stackoverflow.com/questions/40525028/symbols-resolution-in-standalone-intellij-parser)
  * [Intellij plugin in less than 30 mintues](http://bjorn.tipling.com/how-to-make-an-intellij-idea-plugin-in-30-minutes)


### JNI

* [JNI performance](http://www.mastercorp.free.fr/Ing1/Cours/Java/java_lesson1/doc/Tutorial/performance/JPNativeCode_fm.htm)
* [Efficient cooperation between java and native code](https://web.archive.org/web/20120210162557/http://janet-project.sourceforge.net/papers/jnibench.pdf)
* [Best practices for using JNI](https://www.ibm.com/developerworks/java/library/j-jni/)



* [JNI primitive types](http://www.public.iastate.edu/~java/docs/guide/nativemethod/types.doc.html)

  * [JVM bytecode](http://www.javaworld.com/article/2077233/core-java/bytecode-basics.html?page=2)

  * [Introduction to Hotspot](https://www.infoq.com/articles/Introduction-to-HotSpot)


    BaseType Character	Type	Interpretation
    B	byte	signed byte
    C	char	Unicode character code point in the Basic Multilingual Plane, encoded with UTF-16
    D	double	double-precision floating-point value
    F	float	single-precision floating-point value
    I	int	integer
    J	long	long integer
    L   ClassName ;	reference	an instance of class ClassName
    S	short	signed short
    Z	boolean	true or false
    [	reference	one array dimension



* [[Java snippets]]

* [[Java monitoring]]

* [Java exceptions](http://rymden.nu/exceptions.html)

* [[Gradle]] build

* [[Java debugging techniques]]

* [Java Unsafe](http://mydailyjava.blogspot.com/2013/12/the-infamous-sunmiscunsafe-explained.html)
* [Java unsafe](http://mishadoff.com/blog/java-magic-part-4-sun-dot-misc-dot-unsafe/)

* [Running an external process](https://github.com/takipi/jstack/blob/master/src/preemptiveJstack/ProcessInterface.java)

* [Another zlib implementation suitable for flushing contents](http://www.jcraft.com/jzlib/)

  [Some information on Gzip implementation and the Deflate format](http://commandlinefanatic.com/cgi-bin/showarticle.cgi?article=art001)

  [An example implementation](http://www.infinitepartitions.com/art001.html)

* [ByteBuffer class](http://mindprod.com/jgloss/bytebuffer.html)

* [[JVM tuning]]

* [[Functional Java]]

* [[Jetty]]

* [Proycon - Decompiler and code generator](https://bitbucket.org/mstrobel/procyon/overview) (see also [Lutyen](https://github.com/deathmarine/Luyten)) (dex to jar: [jadx](https://github.com/skylot/jadx))

* [CFR - Java decompiler](http://www.benf.org/other/cfr/)

* [Memory cost of data structures on the JVM](http://www.cs.virginia.edu/kim/publicity/pldi09tutorials/memory-efficient-java-tutorial.pdf)

* [[Reflection]]

* [[Concurrency]]

* [[Awesome Java - libraries]](https://github.com/shyiko/awesome-java)

* [Cliff Click's blog](http://www.cliffc.org/blog/)

* [[Java logging - java.util.logging]]

* Reading from resource

    public static Schema getAvroSchema(String schemaFileName) throws IOException {
        try (InputStream is = ClassLoader.getSystemResourceAsStream(schemaFileName)) {
            Schema schema = new Schema.Parser().setValidate(true).parse(is);
            return schema;
        }
    }

#### Libraries

* [TCP/IP implementation](https://github.com/jop-devel/jop/blob/2f038c03d58a47d27a8b851dcb7e73b2b577737d/java/target/src/common/ejip/Tcp.java)

* [Java parser](http://javaparser.org/) and [Java symbol solver](https://github.com/javaparser/javasymbolsolver) for analysing Java code.

#### SQL Libraries/ORM

* [Copalis](https://github.com/gilesjb/copalis.sql)

* [Dalesbred](http://dalesbred.org/docs/reference/)

* [Generate Java models from SQL CREATE statements](https://github.com/square/sqldelight)

#### Mockito

* `nullable(String.class)` to check for String or null

#### Tools

* [Async profiler](https://github.com/leventov/async-profiler)

#### Java modules

* [Using jlink to create a custom java runtime](http://sven.stormbind.net/blog/posts/misc_jigsaw_your_jvm/)
