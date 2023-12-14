[Home](https://github.com/willsephton/devops/wiki)

Authors:
* Iona Pitt
* Blaise Tyree

# What is Selenium?
Selenium is an open-source application used for automatic testing of software in a web browser. Selenium IDE is an extension for browsers that allows users to record specific actions when they visit a site, which can then be translated to Junit tests. We have incorporated Selenium for this task in our project.

# User Guide
First to use Selenium IDE the browser extension must be installed.

<img width="935" alt="image" src="https://github.com/willsephton/devops/assets/91551972/8329afa7-e1e6-41df-aae4-3e5433d00a7f">

after adding the extension a new project can be started with the Record a new test in a new project option.

<img width="402" alt="image" src="https://github.com/willsephton/devops/assets/91551972/98d6db58-2e0c-41c6-bcb9-159ab5efb886">

Make sure to give the project a name and then add the base URL of the page you want to record actions for which in the case of the website should be http://localhost:8080 

once added you can start recording where a window of the page will pop up and you can input the test actions that you would like to be replicated, once done close the page.

<img width="389" alt="image" src="https://github.com/willsephton/devops/assets/91551972/5c3f50cf-3764-4527-aaa8-bbac193113b4">

you can then click on the file click export and click export as JUnit where you can download the JUnit file. 

Open the JUnit file and copy the @test lines of code where you can import the actions into your JUnit integration testing file

<img width="455" alt="image" src="https://github.com/willsephton/devops/assets/91551972/74fde65b-ffea-4467-9867-dc72ca269377">

A test can then be run from there where the actions will be replicated


# Updates to Page

1. Iona Pitt created the page and added definition for Selenium on 03/12/2023
2. Blaise Tyree updated the page and added guides for setting up basic Selenium testing 13/12/2023