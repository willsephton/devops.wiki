[Home](https://github.com/willsephton/devops/wiki/Insert-Team-Name-Here-%E2%80%90-Home)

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

As you can see from the highlighted section above, to make sure that the application can uses a Servlet Component Scan, which is an action performed by spring to search for components that can used across the web application. In this case, it is used to search for the component in folder used to locate the CookieLocaleFilter java page, to find this page.