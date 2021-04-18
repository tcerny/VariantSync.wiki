# Maven
This chapter holds the relevant information for building VariantSync and its components with the Maven build system.

## Code of Usage
In this section the terminology is explained and after that the do's and dont's aswell as the total build process.

### Terminology
- In de.tubs.variantsync the pom.xml is called **MAIN POM**
- Every other de.tubs.variantsync.core.* project has its own pom.xml, so called **CHILD POM**s
- In de.variantsync.core the pom.xml is called **LIB POM**

### Principles
- There is a difference between building the eclipse plugin and the `AST` library.
- Keep the main pom **dependency free**. In order to avoid depdency issue like mixed versions, cross dependencies, etc keep the dependencies for each child project in its child pom. In contrast to this, the lib pom is allowed to define dependencies.
- Do **not** define any kind of java version or something like this anywhere in the eclipse build process!. Tycho in version `2.1.0` internally uses **Java 11**. Every try to use a java version below 11 in the eclipse plugin build process would therefore fail. The only way to specify a java version for eclipse is in the `MANIFEST.MF` In contrast to this, the lib pom is allowed to define java version.

### Build
The main pom defines the build cycle for building the eclipse project. For this, every build step (which would normally include the maven compiler, etc) is changed to use Tycho components. Tycho is for integrating Maven with Eclipse (and OSGI). This is a so called **manifest first build** because its build process (not exclusively) relays on the information given in the `MANIFEST.MF` in de.tubs.variantsync.core/META-INF.

At the moment building the library is a seperate call of the Maven build for the `AST` library. The library does not have any MANIFEST.MF and therefore can not be build with the main pom. Building the library is so called **pom first build**. Since it is not possible in Maven to mix manifest and pom first builds, we need to manually navigate in the de.tubs.variantsync or de.variantsync.core folder and execute a Maven build command like `mvn clean install`.

#### Linking plugin and library
Due to the problem of building manifest and pom first builds, as explained above, the **build order** of the library and eclipse plugin is important. The best way is to navigate in library and execute the Maven build command. After a successfull build, copy the .jar file in the library subfolder `target` to the subfolder `lib` in `de.tubs.variantsync.core`. After this, build the eclipse plugin using the main pom. This process is done automatically by the `vsBuild.sh` script. 

The **real linking** is done in the `MANIFEST.MF` in the section `Bundle-ClassPath`. Here it is defined to use `lib/<VariantSyncLibJarName>.jar` (where `<VariantSyncLibJarName>` is placeholder for this wiki).





