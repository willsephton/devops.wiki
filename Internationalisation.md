[Home](https://github.com/willsephton/devops/wiki) - i18n functionality created and implemented by Kyle Roberts, documentation first added on 27/11/2023

Authors:
* Kyle Roberts

# What is i18n
Internationalization (i18n) is the process of designing and developing software so it can be adapted for users of different cultures and languages.

# User Guide
### How to Change Language

To change language, you would need to navigate to the homepage of the Insert Team Name Here Application, you then press the 'Change Language' button in the NavBar:

![Choose Language Button](https://github.com/willsephton/devops/assets/115091926/2574ed58-793e-4a3d-a3bd-2fdddb7baf45)

After this, it will take you to the Change Language page within the application:

![Change Language Page](https://github.com/willsephton/devops/assets/115091926/5f4737f6-b4f0-478c-9982-cabd8f9d9ffd)

You then need to select a language from one of the three options (English, German or French) presented (For this demo I chose German):

![Change Language Page select option](https://github.com/willsephton/devops/assets/115091926/3fa81d84-d005-41f1-8bbe-3805db804536)

This will then give you a confirmation message when the language has been changed:

![Language Chosen and Changed](https://github.com/willsephton/devops/assets/115091926/ef97a849-a554-49ca-9c3e-daa7e26d7962)

Once this is complete, you then click the home button at the top of the page:

![Language Chosen and Changed Home button highlight](https://github.com/willsephton/devops/assets/115091926/19ac58ce-54af-4dd1-a715-b03f37904900)

This will then take you back to the home page, where you can view the language changes on not only this page but all of them:

![Language In German](https://github.com/willsephton/devops/assets/115091926/9a2b544f-37eb-41b0-a181-4c7cd886db05)

Finally, if you want to change the language again, press the 'Change Language' button again, or above its written as 'Sprache ändern', in French this is written as 'Changer de langue'. This will then take you to the change language page again, however, this time the language of that page will be in German:

![Language Changed in Different Language](https://github.com/willsephton/devops/assets/115091926/2ba73678-b45a-48f3-aa42-c1011644f308)

Above was a guide on how to change the language when running the application, below this is documentation for a developer should they wish to make any changes to the code or how it works. 

# Developers Guide

### Code that Allows i18n to Work

Firstly, a developer needs to know how the backend works before knowing how the frontend works, below is how the MapApplication Java page (which initialises the entire application) calls the Java code from CookieLocaleFilter page, to enabled the frontend to use the languages. This can be seen below:

![Map Application Java Page](https://github.com/willsephton/devops/assets/115091926/6888b4af-50fa-4823-988c-d5a8d0ce0110)

As you can see from the highlighted section above, to make sure that the application can uses a Servlet Component Scan, which is an action performed by spring to search for components that can used across the web application. In this case, it is being used to search for the a component in folder location circled, to locate the CookieLocaleFilter java page and use it across the application.

Within this page is a method that is used for each incoming request, checking if a parameter cookieLocale is available. If yes, its value will be set to browser cookie with the key _lang_.

![Cookie Locale Filter Page](https://github.com/willsephton/devops/assets/115091926/74f203bc-b58e-4fd4-9d20-e35d63b0aa0c)

After this, a resource bundle is created as a properties file which contain key-value pairs. Each value is a message which we want to show on the page. Whereas the key will be used to refer to that value on our JSP page. Thus, for each supported language, we will have one specific properties file. English: messages.properties, German: messages_de.properties and French: messages_fr.properties. Seen below:

![Message Property Files](https://github.com/willsephton/devops/assets/115091926/62b6009d-0d13-4ae8-897c-51e1e3091936)

You then need to create the page in order to access the functionality in the front end. I called the page to enable a user to change language - changeLocaleSping.jsp, not only this but the page needs to be called in the PageController.java file in org.solent.spring.map.controller folder structure, as shown below:

![Page Controller Page](https://github.com/willsephton/devops/assets/115091926/86782725-711d-46c6-afe0-4e8366b4a499)

After this, it is time to add the functionality to a JSP page:

![How the Cookie Locale Filter is called in the jsp pages](https://github.com/willsephton/devops/assets/115091926/3cc6c93e-e775-49f1-a726-0a8d65868df1)

To localize a JSP page we use JSTL (stored in the POM file) in combination with the resource bundles, in order to make use of them we use the prefix 'fmt' shown above and the `<fmt:setBundle>` tag to set the resource bundle. Because our resource bundle file is messages.properties, thus, we set the value of basename attribute as messages.

We can then access the cookie value by using the expression `cookie['lang'].value` (in the `<fmt:setLocale>` and the `<html>` tags). Allowing the page to use that value as the preferred locale.

jstl and javax.servlet-api dependencies are stored in our pom.xml file:

![POM file](https://github.com/willsephton/devops/assets/115091926/42783a01-461d-4dfe-9ba8-ae184570c1ac)

Finally, we then use `<fmt:message>` tag to refer to the defined key in our properties file, calling the key-value pair using the 'key' attribute. As shown below:

![How to use the values from the message properties in webpage](https://github.com/willsephton/devops/assets/115091926/9a2bb826-27f1-4bfb-8f2c-af82f0affec7)

If you are planning on creating a new page, I would suggest checking the message property files for any message labels that already exist and making use of them, before adding your own labels. This is to not only save storage space but also reduce the risk of duplication, which may cause issues within the application.

### Class Diagram

![image](https://github.com/willsephton/devops/assets/115091926/a76be12d-33a2-41ab-8d7e-9052dfeaf36e)

As you can see above, this is the class diagram is for how i18n works within our application. It starts with the CookieLocaleFilter filter which, for each incoming request, will check if a parameter cookieLocale is available. If yes, its value will be set to browser cookie with the key lang.
This is then called in the MapApplication as a `@ServletComponent` (above the class), as it scans the folder where the CookieLocaleFilter page is stored, to get the pertinent information. 

This is then passed through the page controller which gets each JSP page which is then used within the application. Within the webpages, this uses a key-value pair with the key of `lang`. We then access this cookie value by using the expression `cookie['lang'].value`. Thus, our page will use that value as preferred locale.

Furthermore, resource bundles are the message.properties files which contain the key-value pairs for the text. Each value is a message which we want to show on the page. Whereas the key will be used to refer to that value on our JSP page. Thus, for each supported language, we will have one specific properties file which is; English, German and French. 

This is brought onto a webpage by the setting the `<fmt:setBundle>` tag to the resource bundle, we then use the `<ftm:message>` tag to refer to the defined key in our properties file.

# Updates to Page

1. Kyle Roberts created the page and added information up to the 'Class Diagrams' section on the 27/11/2023
2. Kyle Roberts add to the 'Class Diagrams' section on the 10/12/2023