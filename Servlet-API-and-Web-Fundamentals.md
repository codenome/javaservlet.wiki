In this topic  we will address issues such as:

 1.  Tomcat instalation
 1.  Configuration web project
 1.  Create servlet
 1.  How does an HTML page and WebContent folder
 1.  Lib Folder
 1.  Receive client parameter and receive data from te server

1. Tomcat Instalation
In this project we use **Tomcat 7.0 or higher** in order for the project to be executed locally at the address localhost:8080.
To install Tomcat Server, <a href="http://tomcat.apache.org/">you nedd this link and check Tomcat documentation for you Operating System.</a>

1. This project is based in the _Alura Course_. <a href="https://drive.google.com/open?id=0Bwx6Ti36NEruQmpPZkk1UUNOSTQ">You can download this link</a>. Next, importing project.

1. What is the WebContent folder?
When we access the localhost:8080/gerenciador, automatically the Tomcat server will seek the index.html or index.jsp.

But why did Tomcat Server search these files?
Within WebContent, we have the WEB-INF directory, whithin is a hidden directory of our application. In the words, we will not be able to access via URI, but within that directory we have a web.xml file, where, which contains the file that start our project, namely, Tomcat search index.jsp or index.html files.

Integrated into the WEB-INF folder, we have the lib directory, which possess all the necessary libraries to implement our project.

1. Create a Servlet: Starting our appointment
We can create new package in our project, it will be called br.com.thiago.gerenciador.web. And within that package, we'll create a class called BuscaEmpresa.

Extends Class BuscaEmpresa. See: <br>
`public class BuscaEmpresa extends HttpServlet`

1. doGet Method
Now with our extended class