# 🌱 Spring Boot – Introduction

> 📚 **Topic:** Introduction to Spring Boot  
> 🎯 **Goal:** Understand Spring, Spring Boot, Auto Configuration, Embedded Servers, and Deployment.

---

## 🟢 1. What is Spring Framework?

**Spring** is a very popular Java framework used to develop enterprise-level Java applications.

It provides:
- Helper classes and libraries.
- Annotations to reduce boilerplate code.
- Dependency Injection (DI).
- Application configuration.
- Web application development support.
- Database integration.

### 💡 Problem with Traditional Spring

Developing a traditional Spring application involves several manual configurations.

| Problem | Explanation |
|---|---|
| 📦 Dependencies | Which JAR files should we include? |
| ⚙️ Configuration | How should we configure the application? |
| 📄 XML Configuration | Should we use XML or Java configuration? |
| 🌐 Server Setup | How do we install Tomcat, JBoss, etc.? |
| 🔗 Dependency Conflicts | How do we manage conflicting dependencies? |

**Main Problem:** Developers spend more time configuring the application instead of developing actual business logic.

---

## 🟢 2. What is Spring Boot?

**Definition:**

Spring Boot is a Java-based framework built on top of the Spring Framework that simplifies Spring application development by reducing manual configuration.

### ✨ Main Features of Spring Boot

1. **Auto Configuration**
   - Automatically configures your application based on the dependencies available in the classpath and application properties.

2. **Dependency Management**
   - Starter dependencies simplify adding required libraries.
   - Helps manage compatible dependency versions.

3. **Embedded Server**
   - Provides built-in support for HTTP servers.
   - No need to install a separate server for standalone applications.

4. **Less Configuration**
   - Reduces manual XML and Java configuration.

5. **Standalone Application**
   - Applications can run independently using a JAR file.

### 🎯 Why Spring Boot?

| Traditional Spring | Spring Boot |
|---|---|
| More manual configuration | Auto configuration |
| More dependency management work | Starter dependencies |
| External server often required | Embedded server available |
| More setup time | Faster setup |
| More initial complexity | Easier to get started |

---

## 🟢 3. Relationship Between Spring and Spring Boot

**Important:** Spring Boot does NOT replace Spring Framework.

Spring Boot uses the Spring Framework internally.

Think of it this way:

- Spring Framework provides the core functionality.
- Spring Boot simplifies the configuration and setup.
- Spring Boot uses Spring technologies behind the scenes.

### 🏗️ Architecture Overview

```text
             SPRING BOOT
                  |
       -----------------------
       |          |          |
   Auto Config  Starters   Embedded
                           Server
                  |
           SPRING FRAMEWORK
                  |
       -----------------------
       |          |          |
   Spring Core  Spring MVC  Spring AOP
       |
   Dependency Injection
```

### 🔑 Important Spring Technologies

| Technology | Purpose |
|---|---|
| Spring Core | Core functionality and Dependency Injection |
| Spring AOP | Aspect-Oriented Programming |
| Spring MVC | Building web applications |
| Spring REST | Developing RESTful APIs using Spring MVC |
| Spring Boot | Simplifies Spring application setup and configuration |

> 🧠 Remember: Spring Boot makes Spring easier to use. Both work together.

---

## 🟢 4. Spring Initializr

**Spring Initializr** is an online tool used to quickly create a Spring Boot project.

🌐 Website: https://start.spring.io/

### ⚙️ How to Create a Spring Boot Project?

1. Open https://start.spring.io/
2. Select the project type:
   - Maven
   - Gradle
3. Select the programming language (Java).
4. Choose the Spring Boot version.
5. Enter project details:
   - Group
   - Artifact
   - Name
   - Package name
6. Select the required dependencies.
7. Click **Generate**.
8. Download the ZIP file.
9. Extract and import it into your IDE.

### 💻 Supported IDEs

- Eclipse
- IntelliJ IDEA
- NetBeans
- Spring Tool Suite (STS)
- Visual Studio Code

### 📦 What Does Spring Initializr Generate?

It generates a ready-to-use project structure containing:

- Maven or Gradle configuration.
- Main application class.
- Application properties file.
- Project dependencies.
- Basic folder structure.

---

## 🟢 5. Embedded HTTP Server

One of the most useful features of Spring Boot is its **Embedded HTTP Server**.

### ❓ What is an Embedded Server?

An embedded server is a web server packaged within your application, allowing the application to run without installing a separate server.

### 🚀 Supported Embedded Servers

| Server | Description |
|---|---|
| Tomcat | Popular Java web server |
| Jetty | Lightweight Java web server |
| Undertow | High-performance web server |

### 🏗️ Traditional Application vs Spring Boot Application

**Traditional Approach:**

```text
Java Application
       |
       v
External Tomcat Server
       |
       v
     Browser
```

You need to install and configure Tomcat separately.

**Spring Boot Approach:**

```text
Spring Boot Application
       |
       |-- Application Code
       |
       |-- Embedded Tomcat
       |
       v
   Running Application
       |
       v
     Browser
```

> 💡 The embedded server is packaged with the executable application. This makes deployment simpler.

---

## 🟢 6. Running a Spring Boot Application

Spring Boot applications can run in two ways.

### Method 1: Run Through IDE

You can run the main Spring Boot application class directly from your IDE.

Example:

```java
@SpringBootApplication
public class MyCoolAppApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            MyCoolAppApplication.class, args
        );
    }
}
```

The application starts, and the embedded server is launched automatically.

### Method 2: Run Through Command Line

Spring Boot can package your application as an executable JAR file.

Example:

```bash
java -jar mycoolapp.jar
```

### 🔍 What Happens Internally?

1. Java executes the JAR file.
2. Spring Boot initializes the application.
3. Auto configuration takes place.
4. Embedded Tomcat starts.
5. Your application becomes available through HTTP.

**Result:** Your application runs independently without manually starting Tomcat.

---

## 🟢 7. JAR vs WAR Deployment

Spring Boot supports two deployment approaches.

### 📦 JAR (Java Archive)

A JAR file can contain:
- Application code.
- Required dependencies.
- Embedded server.

**Example:**

```bash
java -jar mycoolapp.jar
```

**Advantages:**
- Standalone application.
- Embedded server included.
- Easy deployment.
- No separate Tomcat installation required.

### 📦 WAR (Web Application Archive)

A WAR file is used to deploy an application to an external application server.

It is useful when an organization already maintains a shared Tomcat or another compatible servlet container.

**Deployment Architecture:**

```text
           External Tomcat Server
                    |
        --------------------------
        |            |           |
     Travel.war  Shopping.war  MyApp.war
```

Multiple applications can be deployed on the same external server.

### 🔥 JAR vs WAR Comparison

| Feature | JAR | WAR |
|---|---|---|
| Full Form | Java Archive | Web Application Archive |
| Embedded Server | Usually included in executable Spring Boot JAR | Not packaged as its runtime server |
| Deployment | Run independently | Deploy to external server |
| Server Installation | Not separately required | External server required |
| Execution | `java -jar` | Deploy to Tomcat or compatible server |

> 🎯 Interview Point: Spring Boot supports both executable JAR deployment and traditional WAR deployment.

---

## 🟢 8. Frequently Asked Questions (FAQs)

### ❓ Q1. Does Spring Boot replace Spring MVC and Spring REST?

**Answer:** No.

Spring Boot does not replace Spring MVC, Spring REST, Spring Core, or Spring AOP.

Instead, it uses these technologies internally and simplifies their configuration.

### ❓ Q2. Does Spring Boot execute faster than traditional Spring?

**Answer:** Not necessarily.

Spring Boot uses the same underlying Spring Framework components. Its primary purpose is to simplify development and configuration, not to make application code inherently faster.

### ❓ Q3. Do I need a special IDE for Spring Boot?

**Answer:** No.

You can use any IDE or even a plain text editor with Maven or Gradle.

Some popular IDEs are:

- Eclipse
- IntelliJ IDEA
- NetBeans
- Spring Tool Suite (STS)
- VS Code

### ❓ Q4. Do I need to install Tomcat separately?

**Answer:** No, if you use the default embedded Tomcat setup.

Spring Boot can include an embedded server within your executable JAR.

However, you can also deploy a WAR file to an externally installed server.

### ❓ Q5. Can Spring Boot applications run independently?

**Answer:** Yes.

You can execute an executable Spring Boot JAR using:

```bash
java -jar application.jar
```

---

## 🟡 9. Important Interview Questions

**1. What is Spring Boot?**

Spring Boot is a Java framework built on top of Spring that simplifies application development through auto configuration, starter dependencies, and embedded servers.

**2. What is the main advantage of Spring Boot?**

It reduces manual configuration and makes Spring application development faster and easier.

**3. What is Auto Configuration?**

Auto Configuration automatically configures Spring components based on the dependencies available in the classpath and application properties.

**4. What is an Embedded Server?**

An embedded server is a web server packaged within an application, allowing it to run independently without requiring a separate server installation.

**5. Name three embedded servers supported by Spring Boot.**

- Tomcat
- Jetty
- Undertow

**6. What is Spring Initializr?**

Spring Initializr is an online project-generation tool used to create Spring Boot projects with selected dependencies and configurations.

**7. What is the difference between Spring and Spring Boot?**

Spring is the core Java application framework, whereas Spring Boot simplifies Spring application setup, configuration, and deployment.

**8. Can Spring Boot applications be deployed as WAR files?**

Yes. Spring Boot supports WAR deployment to external servlet containers such as Tomcat.

**9. How do you run an executable Spring Boot JAR?**

```bash
java -jar application.jar
```

**10. Does Spring Boot replace Spring MVC?**

No. Spring Boot uses Spring MVC and other Spring technologies internally.

---

## 🔵 10. Quick Revision – Remember These Points

| Concept | Remember |
|---|---|
| Spring | Java application framework |
| Spring Boot | Simplifies Spring development |
| Auto Configuration | Automatic application configuration |
| Starter Dependencies | Simplified dependency management |
| Embedded Server | Server included with application |
| Tomcat | Popular embedded server |
| Spring Initializr | Creates Spring Boot projects |
| JAR | Standalone executable application |
| WAR | Deployment to an external server |
| IDE | No special IDE required |

### ⭐ Most Important Takeaways

1. Spring Boot is built on top of Spring Framework.
2. Spring Boot reduces manual configuration.
3. Auto Configuration is one of its main features.
4. Spring Boot supports embedded Tomcat, Jetty, and Undertow.
5. Spring Initializr helps generate Spring Boot projects.
6. Spring Boot applications can run independently using executable JAR files.
7. Spring Boot also supports traditional WAR deployment.
8. Spring Boot does not replace Spring MVC, Spring Core, or Spring AOP.

---

## 📝 11. Self-Assessment

Test your understanding before moving to the next lesson.

- [ ] Can I explain what Spring Framework is?
- [ ] Can I explain why Spring Boot was introduced?
- [ ] Do I understand the relationship between Spring and Spring Boot?
- [ ] Do I know what Auto Configuration means?
- [ ] Can I create a project using Spring Initializr?
- [ ] Can I explain what an Embedded Server is?
- [ ] Do I understand JAR and WAR deployment?
- [ ] Can I run a Spring Boot application using the command line?

**🎯 Learning Goal:** You should be able to explain why Spring Boot is used, how it simplifies Spring development, and how a Spring Boot application runs and gets deployed.

---

🌟 **END OF LESSON 01 – INTRODUCTION TO SPRING BOOT**

*Next Topic: Creating Your First Spring Boot Application.*