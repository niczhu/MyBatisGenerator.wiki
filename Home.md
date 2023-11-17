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
--------------------DB 连接地址修改-------------------------
在DbUtil中修改


----------------------Main.java 修改----------------------------
package com.chn.mybatis.gen;

import com.chn.mybatis.gen.def.TableMetadata;
import com.chn.mybatis.gen.trans.TableTrans;
import com.chn.mybatis.gen.utils.DBUtils;
import org.apache.commons.io.FileUtils;
import org.beetl.core.Configuration;
import org.beetl.core.GroupTemplate;
import org.beetl.core.Template;
import org.beetl.core.resource.FileResourceLoader;

import java.io.File;
import java.io.IOException;
import java.sql.Connection;
import java.sql.DatabaseMetaData;

public class Main {

    private static final String EOL = System.getProperty("line.separator");
    public static final String ROOT_FILE_PATH = Main.class.getResource("/").getPath().replace("%20", " ");
    public static final String PACKAGE_PATH = ROOT_FILE_PATH + "com/chn/mybatis/gen/tpl";
    //    public static final File GEN_FOLDER = new File(ROOT_FILE_PATH + "../gen");
    public static final File GEN_FOLDER = new File("你的本地要保存生成文件的目录\\gen");
    public static final String GEN_PACKAGE = "com.test.tmp";
    public static GroupTemplate group = null;

    static {
        try {
            String root = PACKAGE_PATH;
            System.out.println("root===>" + root);
            FileResourceLoader fileResourceLoader = new FileResourceLoader(root, "utf-8");
            GroupTemplate groupTml = new GroupTemplate(fileResourceLoader, Configuration.defaultConfiguration());
            group = groupTml;
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }

    public static void main(String[] args) throws Exception {
        Connection conn = DBUtils.getConn();
        DatabaseMetaData dbmd = DBUtils.getDatabaseMetaData(conn);
        String dbType = dbmd.getDatabaseProductName();
        DBUtils.loadMetadata(dbmd);

        for (String tableName : TableMetadata.getAllTables().keySet()) {
            generateXml(tableName, dbType);
            generateDao(tableName, dbType);
            generateEntity(tableName, dbType);
            generateService(tableName, dbType);
            generateWeb(tableName, dbType);
            generateDatatableHtml(tableName, dbType);
            generateDialogInfoHtml(tableName, dbType);
            generateDialogUpdateHtml(tableName, dbType);
        }
    }

    private static void generateDialogInfoHtml(String tableName, String dbType) throws Exception {
        Template template = group.getTemplate(dbType + "-dialog-info-html.txt");
        if (template == null) throw new RuntimeException(String.format("未支持的数据库类型【%s】", dbType));
        TableTrans trans = TableTrans.find(tableName);
        template.binding("package", GEN_PACKAGE);
        template.binding("table", trans);
        template.binding("title", "tableName管理");
        template.binding("startTag_", "${");
        template.binding("endTag_", "}");
        writeTag(trans, "/list/" + trans.getLowerStartClassName() + "-info.jsp");
        File writFile = new File(GEN_FOLDER, "/list/" + trans.getLowerStartClassName() + "-info.jsp");
        System.out.println(writFile.getAbsolutePath());
        FileUtils.write(writFile, template.render(), "UTF-8", true);
    }

    private static void generateDialogUpdateHtml(String tableName, String dbType) throws Exception {
        Template template = group.getTemplate(dbType + "-dialog-update-html.txt");
        if (template == null)
            throw new RuntimeException(String.format("未支持的数据库类型【%s】", dbType));
        TableTrans trans = TableTrans.find(tableName);
        template.binding("package", GEN_PACKAGE);
        template.binding("table", trans);
        template.binding("title", "tableName管理");
        template.binding("startTag_", "${");
        template.binding("endTag_", "}");
        writeTag(trans, "/list/" + trans.getLowerStartClassName() + "-update.jsp");
        File file = new File(GEN_FOLDER, "/list/" + trans.getLowerStartClassName() + "-update.jsp");
        System.out.println(file.getAbsolutePath());
        FileUtils.write(file, template.render(), "UTF-8", true);
    }

    private static void writeTag(TableTrans trans, String basePath) throws Exception {
        StringBuffer buffer = new StringBuffer();
        buffer.append("<%@ page language=\"java\" contentType=\"text/html; charset=UTF-8\"	pageEncoding=\"UTF-8\"%>")
                .append(EOL);
        buffer.append("<%@ taglib prefix=\"c\" uri=\"http://java.sun.com/jsp/jstl/core\"%>").append(EOL);
        buffer.append("<%@ taglib prefix=\"fmt\" uri=\"http://java.sun.com/jsp/jstl/fmt\"%>").append(EOL);
        buffer.append("<c:set var=\"ctx\" value=\"${pageContext.request.contextPath}\" />").append(EOL);
        FileUtils.write(new File(GEN_FOLDER, basePath), buffer.toString());
    }

    private static void generateDatatableHtml(String tableName, String dbType) throws Exception {
        Template template = group.getTemplate(dbType + "-datatable-html.txt");
        if (template == null) throw new RuntimeException(String.format("未支持的数据库类型【%s】", dbType));
        template.binding("startTag_", "${");
        template.binding("endTag_", "}");
        template.binding("title", "tableName管理");
        template.binding("addEntity", "添加");
        template.binding("startTime", "开始时间");
        template.binding("endTime", "结束时间");
        template.binding("searchText", "searchText");
        template.binding("searchButton", "searchButton");
        template.binding("export", "导出");
        template.binding("name", "操作");
        template.binding("infoName", "详细");
        template.binding("deleteName", "删除");
        template.binding("updateName", "更新");

        TableTrans trans = TableTrans.find(tableName);
        template.binding("package", GEN_PACKAGE);
        template.binding("table", trans);
        writeTag(trans, "/list/" + trans.getLowerStartClassName() + "-list.jsp");
        File writFile = new File(GEN_FOLDER, "/list/" + trans.getLowerStartClassName() + "-list.jsp");
        System.out.println(writFile.getAbsolutePath());
        FileUtils.write(writFile, template.render(), "UTF-8", true);
    }

    //
    private static void generateXml(String tableName, String dbType) throws Exception {
        Template template = group.getTemplate(dbType + "-dao-xml.txt");
        if (template == null) {
            throw new RuntimeException(String.format("未支持的数据库类型【%s】", dbType));
        }

        TableTrans trans = TableTrans.find(tableName);
        template.binding("package", GEN_PACKAGE);
        template.binding("table", trans);
        String render = template.render();

        String daoXmlFileName = "/mapper/" + trans.getUpperStartClassName() + "Dao.xml";
        System.out.println(daoXmlFileName);
        File writFile = new File(GEN_FOLDER, daoXmlFileName);
        System.out.println("输入文件路径=>" + writFile.getAbsolutePath());
        FileUtils.write(writFile, render, "UTF-8");
    }

    private static void generateDao(String tableName, String dbType) throws Exception {
        Template template = group.getTemplate(dbType + "-dao-java.txt");
        if (template == null) throw new RuntimeException(String.format("未支持的数据库类型【%s】", dbType));
        TableTrans trans = TableTrans.find(tableName);
        template.binding("package", GEN_PACKAGE);
        template.binding("table", trans);
        File file = new File(GEN_FOLDER, "/dao/" + trans.getUpperStartClassName() + "Dao.java");
        System.out.println(file.getAbsolutePath());
        FileUtils.write(file, template.render(), "UTF-8");
    }

    private static void generateWeb(String tableName, String dbType) throws Exception {
        Template template = group.getTemplate(dbType + "-web-java.txt");
        if (template == null) throw new RuntimeException(String.format("未支持的数据库类型【%s】", dbType));
        TableTrans trans = TableTrans.find(tableName);
        template.binding("package", GEN_PACKAGE);
        template.binding("table", trans);
        File writFile = new File(GEN_FOLDER, "/controller/" + trans.getUpperStartClassName() + "Controller.java");
        System.out.println(writFile.getAbsolutePath());
        FileUtils.write(writFile, template.render(), "UTF-8");
    }

    private static void generateService(String tableName, String dbType) throws Exception {
        Template template = group.getTemplate(dbType + "-service-java.txt");
        if (template == null) throw new RuntimeException(String.format("未支持的数据库类型【%s】", dbType));
        TableTrans trans = TableTrans.find(tableName);
        template.binding("package", GEN_PACKAGE);
        template.binding("table", trans);
        File file = new File(GEN_FOLDER, "/service/" + trans.getUpperStartClassName() + "Service.java");
        System.out.println(file.getAbsolutePath());
        FileUtils.write(file, template.render(), "UTF-8");
    }

    private static void generateEntity(String tableName, String dbType) throws Exception {
        Template template = group.getTemplate(dbType + "-domain.txt");
        if (template == null) throw new RuntimeException(String.format("未支持的数据库类型【%s】", dbType));
        TableTrans trans = TableTrans.find(tableName);
        template.binding("package", GEN_PACKAGE);
        template.binding("table", trans);
        File file = new File(GEN_FOLDER, "/entity/" + trans.getUpperStartClassName() + ".java");
        System.out.println(file.getAbsolutePath());
        FileUtils.write(file, template.render());
    }
}


