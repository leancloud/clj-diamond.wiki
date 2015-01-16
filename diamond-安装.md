diamond 安装
-----------------

1. 获得 `diamond` 代码
`svn checkout http://code.taobao.org/svn/diamond/trunk`

2. `diamond` 编码从GBK到UTF-8(如不转化可省略，部分java代码指定GBK编码未转化)
   ```bash
   find . -iname "*.java" -exec sh -c "iconv -f GBK -t UTF-8 {} > {}.to" \;
   find . -iname "*.java" -exec sh -c "rm {}" \;
   find . -iname "*.java.to"|sed 's/.java.to//'|xargs -n1 -I {} mv {}.java.to {}.java
   ```
   修改 `diamond` 根目录下的 `pom.xml`
   添加
   ```xml
   <properties>
       <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
   </properties>
   ```

3. 修改 `diamond-utils/src/main/java/com/taobao/diamond/common/Constants.java` 文件中的
    - `DEFAULT_PORT = your server port`
    - `HTTP_URI_FILE = "/diamond-server/config.co"`
    - `CONFIG_HTTP_URI_FILE = "/diamond-server/diamond"` 此文件在 `tomcat` 中的 `webapps` 中的 `diamond-server` 中，为server的ip列表，
    - `HTTP_URI_LOGIN = "/diamond-server"`
    - `DEFAULT_USERNAME = "abc"`
    - `DEFAULT_PASSWORD = "123"`
    - 并在 hosts 文件中加入 `diamond-server-ip a.b.c` etc `127.0.0.1 a.b.c`

4. 安装 `tomcat7` `maven`

5. 在根目录下执行 `mvn clean install -Dmaven.test.skip` ，Build 完成后进入 `diamond-server` 目录执行 `mvn clean package -Dmaven.test.skip`，在 `diamond-server` 目录中会产生 `target/diamond-server.war` 文件 部署此应用。在 `/path/to/webapps/diamond-server` 创建名为 `diamond` 文件，每行为 `diamond-server` 的 ip ，