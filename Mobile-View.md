[Home](https://github.com/willsephton/devops/wiki) - Mobile View functionality created and implemented by Quinn Toye, documentation first added on 30/11/2023 by Quinn Toye

Authors:
* Quinn Toye


# What is a Mobile View?

Due to the mass variety of smart devices today, from desktop computers to smartphones, each with their own aspect ratios and resolutions, web applications need to be adaptable.

Therefore the client side view of a web application must be able to automatically adjust its page contents based on the size of the browser's viewpoint. The changes could include but are not limited to:
* Resizing sections (headers/images/text)
* Reformatting features (navigation panels/interactive forms)


# User Guide

### Changing webpage window size

From a user perspective, handling viewpoint changes should require no effort whatsoever. The webpage should load to the correct size immediately based on the size of the device display/window.

![mapFullSize](https://github.com/willsephton/devops/assets/91551377/5d059017-f0ca-41dd-b33f-09619399734d)
![mapMedSize](https://github.com/willsephton/devops/assets/91551377/4d4a54f2-c0e5-42f1-8e29-d862d9190213)
![mapMobileSize](https://github.com/willsephton/devops/assets/91551377/daa26148-09c6-44f5-8478-ae36782ce0f2)
![mapMobileSizeNav](https://github.com/willsephton/devops/assets/91551377/8b0c851a-8348-4b32-9bbb-64426ce65b61)


# Developers Guide

### Viewpoint changes

The styling of the page was mostly facilitated through the use of Bootstrap (a CSS framework for the development of responsive web pages) which made the creation of the mobile view quite simple. 

Below is an HTML code snippet that was inserted into the head of each JSP.

`<meta name="viewport" content="width=device-width, initial-scale=1" />`

This meta viewpoint tag automatically sets the page width to the value of `device-width` which is 100vww (100% of the viewpoint width). The value `intital-scale` controls the zoom of the page. The default value is 1, but it can be set anywhere from 0.1-10 (negative values are dropped).

### Dealing with overflowing elements

Despite the meta tag taking care of a lot of the size changes, there are some elements which need to extra changes added to them. Specifically in this case, the tables to display map points and users in the `PointsListJSP.jsp` and `user.jsp` pages respectively. This table would extend beyond the standard viewpoint boundaries which made the entire page scroll when a user wished to view the end of the table.

![pointListTableExtend](https://github.com/willsephton/devops/assets/91551377/edc2c81c-0c3f-4862-a177-b4ce0014b487)

The Solution to this was the wrap the entire table in a `div` with the below line of code:

`<div style="overflow-x:auto;">`

This style tag locks the table overflow to inside the div to enable to rest of the page to remain static as the table scrolls.

![pointListTableOverflow](https://github.com/willsephton/devops/assets/91551377/c000a83a-f682-45ab-9c6a-48e69ad256df)



# Updates to Page

1. Quinn Toye completed 'What is a Mobile View?' section - 01/12/2023
1. Quinn Toye added background information to 'User Guide' section (incomplete - images to follow) - 01/12/2023
1. Quinn Toye added background information and some code snippets to to 'Developers Guide' (incomplete - further code snippets and explanations needed) - 01/12/2023
1. Quinn Toye added screenshots to 'User Guide' - 07/12/2023
1. Quinn Toye completed 'Developer's Guide' - 07/12/2023