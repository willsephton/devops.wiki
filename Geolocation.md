[Home](https://github.com/willsephton/devops/wiki) - Mobile View functionality created and implemented by Quinn Toye, documentation first added on 30/11/2023 by Quinn Toye

Authors:
* Quinn Toye


# What is Geolocation?

The process of retrieving and estimating a position of an object is known as geopositioning. One of these positions is known as a geolocation.

# User Guide

In the context of this application, a feature has been added to allow a user to request the latitude and longitude of their current location.

This has been added to the top of `map.jsp` as a simple `section` in the main `article` of the page. It consists of a button, which on click, returns a plain text result of the user's latitude and longitude.

![geolocation](https://github.com/willsephton/devops/assets/91551377/26327b07-4aa1-4a6c-b1d7-5ac87627bdef)

# Developers Guide

### HTML Code

The page view panel to display the result was created as a simple section involving a header, button, and empty results pane:

`<section>
     <p><fmt:message key="label.requestLocation" /></p>
     <button onclick="getLocation()"><fmt:message key="label.requestLocationBtn" /></button>
     <p id="geolocation"></p>
 </section>`

### JavaScript Code

On button click a function is called from a `<script>` place at the base of the `body` which attempts to retrieve the user's geolocation.

![geolocation code](https://github.com/willsephton/devops/assets/91551377/fa6a5bf2-17b2-413f-9797-5c74f33d537c)

**Section 1:**

The target results pane is selected and saved as `x` for easy access.

**Section 2:**

This holds the main section of code which runs the `getLocation` function. This requests the user's location with `navigator.geolocation.getCurrentPosition` and attempts to return this to the user. When calling this command it also calls the `showError` function seen in section 4.

The above runs if the geolocation retrieval is an available function in the browser, otherwise an `else` escape clause displays a message to the user in the results pane `x`.

**Section 3:**

Presenting the retrieved location to user is carried out in this function. An `innerHTML` command is carried out on the results pane formatting the results.

**Section 4:**

If any issues occur when retrieving the user's location, this `showError` function is called which displays a custom error message if they experience one of the following errors:
* Permission denied by device
* Location is unavailable
* Request timed out
* Unknown error


# Updates to Page

1. Quinn Toye completed 'What is Geolocation?' section - 07/12/2023
1. Quinn Toye completed 'User Guide' section - 07/12/2023
1. Quinn Toye completed 'Developers Guide' section - 07/12/2023