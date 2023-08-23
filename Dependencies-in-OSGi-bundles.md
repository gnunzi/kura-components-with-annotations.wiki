One trickly problem is the inclusion of external jar libraries in your Kura Components. In the best case, you can have an error at build time. In the worst case, you can have a non running code if no apparant error.

In general, there are two options to include an external jar library (source: [here](https://stackoverflow.com/questions/16933929/what-is-the-intended-use-case-for-bundle-classpath-in-osgi-bundles)):

>Suppose the code in my bundle uses a library, e.g. Google Guava. I have two choices for packaging my bundle:
>Simply create my bundle with only my own code inside it. The bundle will now have the Import-Package statements that declare a dependency on Guava, and anybody who wants to deploy my bundle into his application will also have to deploy Guava.
>Alternatively I can include a copy of Guava inside my bundle and reference it from my Bundle-ClassPath. Whoever deploys my bundle can deploy just my bundle, and doesn't need to worry about where to get Guava from. In fact, the existence of Guava inside my bundle is an implementation detail, and the deployer doesn't even need to know that I am using it.

The most safe approach is the second one: it creates a bundle with no Import-Package clause. The behaviour at runtime is certain: your code will use the given jar file.

The first approach creates a dependency between bundles. In particular, if the bundle exporting the package is maintaned by an external party, the jar library might get silently updated. You need to trace which jar libraries to import from which bundle.

If two bundles have services exchanging objects, then the classes of these objects _must_ come from the same jar library, i.e. the second approach.

Exports are clarified here: https://bnd.bndtools.org/heads/export_package.html 

Bundle Plugin: https://felix.apache.org/documentation/_attachments/components/bundle-plugin/

Maven phases:https://medium.com/@yetanothersoftwareengineer/maven-lifecycle-phases-plugins-and-goals-25d8e33fa22 