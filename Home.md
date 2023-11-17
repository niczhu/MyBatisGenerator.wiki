The MyBatisGenerator 说明

------------------------------------

    <dependency>
            <groupId>com.ibeetl</groupId>
            <artifactId>beetl</artifactId>
            <version>3.1.8.RELEASE</version>
        </dependency>

     <resources>
            <resource>
                <directory>src/main/resources</directory>
                <includes>
                    <include>**/*.*</include>
                </includes>
                <filtering>true</filtering>
            </resource>
            <resource>
                <directory>src/main/java</directory>
                <filtering>true</filtering>
            </resource>
            <resource>
                <directory>src/main/java/com/chn/mybatis/gen/tpl</directory>
                <includes>
                    <include>**/*.properties</include>
                    <include>*.txt</include>
                </includes>
                <filtering>true</filtering>
            </resource>
    </resources>

--------------------------------------------------


