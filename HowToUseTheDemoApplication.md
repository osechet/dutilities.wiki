The demo application is an empty shell application that can dynamically load Demo classes and display associated panel and sources.

To use it from a Maven project:

* add a dependency to the ddemo module:
```
<dependency>
    <groupId>net.druppi</groupId>
    <artifactId>ddemo</artifactId>
    <version>0.1-SNAPSHOT</version>
</dependency>
```

* add the following profile to your `pom.xml`:
```
<!-- Assembly profile -->
<!--
    The assembly profile can be used when creating the assembly. It
    ensures all the files needed in the assembly have been generated.
    The assembly is created after the package phase. 
    The profile is activated by enabling the performAssembly property:
        -DperformAssembly=true
-->
<profile>
    <id>assembly-profile</id>

    <activation>
        <property>
            <name>performAssembly</name>
            <value>true</value>
        </property>
    </activation>

    <build>
        <plugins>
            <!-- Generate the source jar -->
            <plugin>
                <artifactId>maven-source-plugin</artifactId>
                <executions>
                    <execution>
                        <id>make-sources</id>
                        <phase>package</phase>
                        <goals>
                            <goal>jar</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            <!-- Generate the assembly -->
            <plugin>
                <artifactId>maven-assembly-plugin</artifactId>
                <executions>
                    <execution>
                        <id>make-assembly</id>
                        <phase>package</phase>
                        <goals>
                            <goal>assembly</goal>
                        </goals>
                        <configuration>
                            <descriptors>
                                <descriptor>src/main/assembly/demo.xml</descriptor>
                            </descriptors>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</profile>
```

* create a assembly descriptor, in `src/main/assembly/demo.xml`:
```
<assembly
    xmlns="http://maven.apache.org/plugins/maven-assembly-plugin/assembly/1.1.1"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/xsd/assembly-1.1.1.xsd">
    <id>demo</id>
    <formats>
        <format>zip</format>
    </formats>
    <files>
        <!-- The binary file is put in the demos directory.  -->
        <file>
            <source>${project.build.directory}/${project.artifactId}-${project.version}.jar</source>
            <outputDirectory>demos</outputDirectory>
        </file>
        <!-- The sources are needed to show the source code of each demo.  -->
        <file>
            <source>${project.build.directory}/${project.artifactId}-${project.version}-sources.jar</source>
            <outputDirectory>demos</outputDirectory>
        </file>
        <!-- License information. -->
        <file>
            <source>COPYING</source>
            <outputDirectory>demos</outputDirectory>
        </file>
    </files>
    <dependencySets>
        <!-- The demo application is the executable. -->
        <dependencySet>
            <useProjectArtifact>false</useProjectArtifact>
            <outputDirectory>/</outputDirectory>
            <includes>
                <include>ddemo*</include>
            </includes>
        </dependencySet>
        <!-- All the others dependencies are put in lib. -->
        <dependencySet>
            <useProjectArtifact>false</useProjectArtifact>
            <outputDirectory>lib</outputDirectory>
            <excludes>
                <exclude>ddemo*</exclude>
            </excludes>
        </dependencySet>
    </dependencySets>
</assembly>
```

* Create a new class that implements the `net.druppi.demo.Demo` interface or extends the `net.druppi.demo.AbstractDemo` class. Example:
```
/*
 * TestDemo.java
 *
 * Copyright (C) 2009 Olivier Sechet
 *
 * This library is free software; you can redistribute it and/or modify it
 * under the terms of the GNU Lesser General Public License as
 * published by the Free Software Foundation; either version 2.1 of
 * the License, or (at your option) any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU Lesser General Public License for more details.
 *
 * You should have received a copy of the GNU Lesser General Public License
 * along with this library.  If not, see <http://www.gnu.org/licenses/>.
 */
package myproject;

import javax.swing.JLabel;
import javax.swing.JPanel;

import net.druppi.demo.AbstractDemo;

/**
 * A very simple demo.
 *
 * @author Olivier Sechet
 * @version 1.0 - Nov 26, 2009
 */
public class TestDemo extends AbstractDemo {

    private JPanel panel;

    /**
     * Creates a new TestDemo.
     */
    public TestDemo() {
        super("A test demo");
        createPanel();
    }

    /**
     * {@inheritDoc}
     */
    @Override
    public JPanel getPanel() {
        return panel;
    }

    /**
     * Creates the panel of the demo.
     */
    private void createPanel() {
        panel = new JPanel();
        panel.add(new JLabel("A test demo!!"));
    }
}
```

* Create a `demo.properties` file in `src/main/resources`:
```
# demosList is a comma separated list of demo names. The name is then used 
# as a prefix to define the associated class.
demosList=TestDemo
TestDemo.demoClass=myproject.TestDemo
```

* Generate the assembly file by executing the package goal with the performAssembly property set to true:
```
mvn package -DperformAssembly=true
```

You will get a new zip file in the target directory of your project. Unzip it. You will get the following directories and files:
```
/
+- demos
+- lib
+- ddemo-${version}.jar
```

The demos directory contains your project's jar and the associated sources. The `lib` directory contains all the dependencies (of ddemo and of your project). `ddemo-${version}.jar` is the executable jar to run in order to start the application:
```
java -jar ddemo-${version}.jar
```