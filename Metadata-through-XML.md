# XML and Maven

The standard way to define metadata in a Runway app is through the use of XML. See the Runway XML tutorial for an in depth look at how to create, modify, and delete metadata through XML.  XML files which is ready to be released and have been verified should be placed in the “src/main/domain” directory.  These XML files are tracked and once they have been imported will never be imported again.  The only way to re-import a XML file in the domain directory is to completely drop and rebuild the database.  Using maven, the XML files in the domain directory can be imported with the following pom definition:

    <profile>
      <id>import-schema</id>
      <activation>
        <property>
          <name>import-schema</name>
        </property>
      </activation>
      <build>
        <plugins>
          <plugin>
            <groupId>org.codehaus.mojo</groupId>
            <artifactId>exec-maven-plugin</artifactId>
            <version>1.2.1</version>
            <executions>
              <execution>
                <id>import-schema</id>
                <phase>verify</phase>
                <goals>
                  <goal>java</goal>
                </goals>
                <configuration>
                  <executable>java</executable>
                  <mainClass>com.runwaysdk.dataaccess.io.Versioning</mainClass>
                  <arguments>
                    <argument>${project.basedir}/src/main/domain</argument>
                  </arguments>
                  <systemProperties>
                    <systemProperty>
                      <key>database.user</key>
                      <value>${database.user}</value>
                    </systemProperty>
                    <systemProperty>
                      <key>database.password</key>
                      <value>${database.pass}</value>
                    </systemProperty>
                    <systemProperty>
                      <key>database.name</key>
                      <value>${database.name}</value>
                    </systemProperty>
                  </systemProperties>
                </configuration>
              </execution>
            </executions>
          </plugin>
        </plugins>
      </build>
    </profile>

The maven task could then be run with the following command:

    mvn clean install  -P rebuild-database,import-schema

The XML which is still in the process of being defined should be placed in the “src/main/working” directory.  These XML files are not tracked and can be imported any number of times.  Using maven, the XML files can be imported with the following:

    mvn clean -P unimport-working,import-working

# Metadata Best Practices

1. One of the most important concepts to understand when defining metadata in XML is that once a XML file has been imported on a live system it will never be imported again.  Due to the fact that the XML file will never be imported twice, any subsequent changes made to the metadata defined in the XML file need to be done in new XML files through the use of update, delete, and create tags.  Thus, one of the best practices of defining metadata with XML is that once a XML file has been checked-in to the source repository it should never be modified again.
2. Before creating a new a release, all of the new XML files should be merged into a single XML file.  This XML file will then be considered the master copy of the metadata changes for the release.  Once the merged file has been created the other XML files can be deleted.

# Extending Metadata Definitions

In addition to the standard runway XML tag definitions it is possible to extend the tag library to include app specific XML tags.  There are two components which must be modified in order to extend the standard runway XML definitions.  

First, you must create a new xsd file with the tag extensions.  Say we have a library app and we want to create a book through a custom tag, we need to extend datatype.xsd to include the new book tag.  This can be accomplished through the following library xsd file: 

    <xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
      <xs:redefine schemaLocation="datatype.xsd">
        <xs:complexType name="create">
          <xs:complexContent>
            <xs:extension base="create">
              <xs:choice minOccurs="0" maxOccurs="unbounded">
                <xs:element name="book" type="book" />
              </xs:choice>
            </xs:extension>
          </xs:complexContent>
        </xs:complexType>
      </xs:redefine>

      <xs:complexType name="book">
        <xs:attribute name="title" type="xs:string" use="required" />
      </xs:complexType>
    </xs:schema>

As you can see in library.xsd we are redefining datatype.xsd to extend the “create” element to include the book element as an option in the choice content.  We then define the book element to have a single attribute on it called “title”.

Second, we need to define the behavior for how the system will parse the new tag definitions.  An app must accomplish this through implementing a new ImportPluginIF.    The following code would define the corresponding behavior for library.xsd:

    public class LibraryImportPlugin implements ImportPluginIF
    {
      @Override
      public void register(ImportManager manager)
      {
        manager.register(CreateHandler.class.getName(), new PluginHandlerFactory(manager));
      }

      @Override
      public String getModuleIdentifier()
      {
        return "Library";
      }

      private static class PluginHandlerFactory extends HandlerFactory
      {
        private static final String BOOK_TAG     = "book";


        public PluginHandlerFactory(ImportManager manager)
        {
          this.addHandler(BOOK_TAG, new BookHandler(manager));
        }
      }
    
      private static class BookHandler extends TagHandler
      {
        private static final String TITLE = "title";

        public BookHandler(ImportManager manager)
        {
          super(manager);
        }

        @Override
        public void onStartElement(String localName, Attributes attributes, TagContext context)
        {
          String title = attributes.getValue(TITLE);

          Book book = new Book();
          book.setTitle(title);
          book.apply();
        }
      }
    }

# Defining Front-end modules with metadata

Front-end modules built with the intention of including them as sub-components of other projects must follow a few conventions.  First, because the front-end module will include front-end artifacts such as jsp, js, and controller files they must ultimately be packaged as war file.  Second, the module must package its metadata in the classes/metdata directory.  This can be accomplished through the following resource definition in maven:

      <resource>
        <directory>src/main/domain</directory>
        <filtering>false</filtering>
        <targetPath>${project.basedir}/target/classes/metadata</targetPath>
        <excludes>
          <exclude>**/temp/**</exclude>
          <exclude>**/*.gitignore</exclude>
        </excludes>
      </resource>
