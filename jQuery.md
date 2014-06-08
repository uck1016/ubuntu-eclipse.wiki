* jQuery is a JavaScript library which is used to perform actions on HTML elements
* Prerequisites to understand and work on jQuery: HTML, CSS and JavaScript
* JavaScript is a OOP scripting language, the main difference between Java PL and JavaScript is- with Java we can create  applets which can run on virtual machines or web browsers, where as JavaScript is exclusively run on web browsers. 
* In general we include the jQuery library from CDN(content delivery network), both Google and Microsoft host jQuery.
* jQuery basic syntax would be:
* $(selector).action(); 
  where $ implies a sign to define jQuery.
  selector to find the HTML element(s)
  and action to be performed on the element(s)
***
Examples:
$(".p").hide() - hides all elements with class="p".
$("#banner").hide() - hides the element with id="banner".
And to prevent any jQuery code from running before the document loads, it is considered as a good practice to include all the jQuery funtions inside the method: 
$(document).ready(function(){...//all Jquery methods//...});
***
