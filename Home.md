Welcome to the HelloWorld wiki!

***

# Hello Maven

“Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.”

[Apache Maven](http://maven.apache.org)，是一个软件项目管理与理解工具。Maven一词，美音读[ˈmevən]，意思为专家、内行。

## 基本命令

### 创建一个简单的项目

`mvn -B archetype:generate`

`-DarchetypeGroupId=org.apache.maven.archetypes`

`-DgroupId=com.mycompany.app`

`-DartifactId=my-app`

### 编译应用源文件

`mvn compile`

### 编译测试源文件并执行单元测试

`mvn test`

若仅编译测试源文件并不执行单元测试

`mvn test-compile`

### 创建jar文件

`mvn package`

### 安装jar文件到本地仓库

`mvn install`

#### 清理项目

移除target目录

`mvn clean`

### 创建一个站点

`mvn site`

## 获取属性

