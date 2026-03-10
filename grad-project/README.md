# grad-project

## 项目需求


## 部署文档
# Grad-Project 部署文档
=====================================

## 1. 环境要求
---------------

*   操作系统：Windows 10 或 Linux（Ubuntu 20.04 或以上）
*   Java 版本：JDK 11 或以上
*   依赖库：Gradle 7.5 或以上
*   内存要求：至少 8GB RAM
*   CPU 要求：至少 2 核 CPU

## 2. 安装步骤
--------------

### 2.1 下载 Gradle

1.  访问 [Gradle 官网](https://gradle.org/install/) 下载 Gradle 安装包。
2.  根据操作系统选择相应的安装包。

### 2.2 安装 Gradle

#### Windows：

1.  下载完成后，运行安装包，按照提示安装 Gradle。
2.  安装完成后，重启系统。

#### Linux（Ubuntu）：

1.  打开终端，运行以下命令安装 Gradle：
    ```bash
sudo apt-get update
sudo apt-get install gradle
```
2.  安装完成后，运行以下命令验证 Gradle 版本：
    ```bash
gradle -v
```

### 2.3 下载项目代码

1.  访问 [Grad-Project 仓库](https://github.com/grad-project/grad-project) 下载项目代码。
2.  使用 Git 克隆项目代码：
    ```bash
git clone https://github.com/grad-project/grad-project.git
```

## 3. 配置说明
--------------

### 3.1 项目配置

1.  在项目根目录下，找到 `gradle.properties` 文件。
2.  修改 `gradle.properties` 文件中的配置项：
    ```properties
# 项目名称
project.name=grad-project

# 项目版本
project.version=1.0

# JDK 版本
sourceCompatibility=11
targetCompatibility=11
```

### 3.2 依赖库配置

1.  在项目根目录下，找到 `build.gradle` 文件。
2.  修改 `build.gradle` 文件中的依赖库配置：
    ```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web:2.7.3'
    testImplementation 'org.springframework.boot:spring-boot-starter-test:2.7.3'
}
```

## 4. 启动方式
--------------

### 4.1 使用 Gradle 启动

1.  打开终端，切换到项目根目录。
2.  运行以下命令启动项目：
    ```bash
gradle bootRun
```

### 4.2 使用 IDE 启动

1.  打开 IDE（Eclipse 或 IntelliJ IDEA）。
2.  导入 Grad-Project 项目。
3.  点击 IDE 的运行按钮或按 Shift+F10 启动项目。

## 5. 常见问题
--------------

### 5.1 Gradle 安装失败

*   检查是否下载了正确的 Gradle 安装包。
*   检查是否安装了正确的 JDK 版本。

### 5.2 项目启动失败

*   检查是否配置了正确的 `gradle.properties` 文件。
*   检查是否配置了正确的依赖库。
*   检查是否安装了正确的 JDK 版本。

### 5.3 依赖库冲突

*   检查是否存在依赖库版本冲突。
*   检查是否存在依赖库名称冲突。
*   使用 `gradle dependencies` 命令检查依赖库版本。

## 前端代码
```

```

## 后端代码
```

```