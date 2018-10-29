1、config 默认Git加载

spring.cloud.config.server.git.uri：https://github.com/spring-cloud-samples/config-repo
spring.cloud.config.server.git.searchPaths：配置仓库路径下的相对搜索位置，可以配置多个
spring.cloud.config.server.git.username：访问git仓库的用户名
spring.cloud.config.server.git.password：访问git仓库的用户密码

2、加载本地开发环境

spring.profiles.active=native
spring.cloud.config.server.native.searchLocations=classpath:/config

3、加载 本地物理环境

spring.profiles.active=native
spring.cloud.config.server.native.searchLocations=file:E:\\Java\\Workspaces\\sts\\doc\\file\\config
 
4、加载svn环境  

spring.cloud.config.server.svn.uri=http://localhost:8888/dmeo/development/trunk
spring.cloud.config.server.svn.username=xxx
spring.cloud.config.server.svn.password=xxx
spring.profiles.active=subversion

`
特别注意  svn 环境 需要 引入 SVN jar包 

<groupId>org.tmatesoft.svnkit</groupId>
<artifactId>svnkit</artifactId>
`
