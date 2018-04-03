# springboot framework 解读1
****入口：SpringApplication.run(App.class,args);****

**引导包：org.springframework.boot**

**原spring包：org.springframework**


Classes that can be used to bootstrap and launch a Spring application from a Java main method. By default class will 

**用来引导spring应用，主要做四件事：**

perform the following steps to bootstrap your application: 
•Create an appropriate ApplicationContext instance (depending on your classpath)

**生成一个ApplicationContext实例**

•Register a CommandLinePropertySource to expose command line arguments as Spring properties

**注册一个CommandLinePropertySource对象，可以通过命令行传参作为spring的属性**

•Refresh the application context, loading all singleton beans

**刷新ApplicationContext加载全部单例的组件**

•Trigger any CommandLineRunner beans

**触发所有CommandLineRunner组件**

In most circumstances the static run(Object, String []) method can be called directly from your main method to bootstrap 

**大多数场景下，通过main方法引导启动spring应用即可，高级情况可以先建立SpringApplication实例，再配置，最后调用run方法启动，一般建议使用注解的类来启动，其实可以通过如下**

your application:  @Configuration
 @EnableAutoConfiguration
 public class MyApplication  {

   // ... Bean definitions

   public static void main(String[] args) throws Exception {
     SpringApplication.run(MyApplication.class, args);
   }
 }
 

For more advanced configuration a SpringApplication instance can be created and customized before being run: 
 public static void main(String[] args) throws Exception {
   SpringApplication app = new SpringApplication(MyApplication.class);
   // ... customize app settings here
   app.run(args)
 }
 
SpringApplications can read beans from a variety of different sources. It is generally recommended that a single @Configuration class is used to bootstrap your application, however, any of the following sources can also be used: 

•Class - A Java class to be loaded by AnnotatedBeanDefinitionReader

**类：通过 AnnotatedBeanDefinitionReader加载的类**

•Resource - An XML resource to be loaded by XmlBeanDefinitionReader, or a groovy script to be loaded by 
GroovyBeanDefinitionReader

**资源：通过XmlBeanDefinitionReader加载xml文件或者GroovyBeanDefinitionReader加载的groovy脚本**

•Package - A Java package to be scanned by ClassPathBeanDefinitionScanner

**包：可以被ClassPathBeanDefinitionScanner扫描的包**

•CharSequence - A class name, resource handle or package name to loaded as appropriate. If the CharSequence cannot be 
resolved to class and does not resolve to a Resource that exists it will be considered a Package.

**字符串：合适的类名，资源句柄，包名；如果不能被解析成类，资源，就会被认为包**






