В файле pom.xml изменить:


```
#!xml

                        <!-- http://stackoverflow.com/questions/7821152/disable-a-maven-plugin-defined-in-a-parent-pom -->
                        <phase>none</phase>
                        <!--<phase>compile</phase>-->
```
на

```
#!xml
                        <!-- http://stackoverflow.com/questions/7821152/disable-a-maven-plugin-defined-in-a-parent-pom -->
                        <!--<phase>none</phase>-->
                        <phase>compile</phase>

```

