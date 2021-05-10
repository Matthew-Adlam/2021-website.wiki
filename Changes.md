# Some Changes, with some screenshots and explanations

## Adding Strong Password Checker

This is a bit of a disputed change among users, and I have received negative comments about it. I added it to avoid people being 'lazy' with their passwords, and using very weak passwords such as '1234' or 'password'. However, I believe it is for the greater good, as with it, there is less chance of people with bad intentions getting into other peoples accounts.

## Adding a search bar

A search bar is always useful, to narrow down the searches for a particular query. This is especially useful if a user knows what book they want to search for, say 'The Hunger Games' and all reviews with The Hunger Games in the title will be displayed. The search bar helps users find what they need quicker, also helping the usability heuristic, as this makes it easier on the user.

## Logout Glitch

The logout glitch with logout.php and session destroy was an interesting glitch. How I had the page originally was that I had it redirect you to logout.php with the message "You have been logged out." However, this caused a glitch to actually not log you out. Adding session_start(); before it didn't help either. The solution was redirecting you to logout.php, where the session is destroyed, and then redirecting you to login.php. The user doesn't even see the redirect to logout.php, they just see it going back to login.php.

## Overlapping comments - Bug Fix

As per this screenshot, the comments for a given review overlapped:

![before1](https://user-images.githubusercontent.com/25237716/117216288-9decea00-ae53-11eb-94d5-cd1c4f743da7.JPG)

This is an obvious bug, and needed to be fixed. After too long of trying to fix the problem, I finally found it, by shifting some div elements, as shown below:

![after1](https://user-images.githubusercontent.com/25237716/117216499-fae8a000-ae53-11eb-8f41-d1dc62c997f1.JPG)

This makes it look a lot nicer, and separates everything nicely, in coordination with browse.php aswell.

## Adding reporting and commenting

I developed a reporting and commenting feature, where you can add comments to a review, and report it if a user deems it inappropriate. However, both reporting and commenting require an account, as my code registers the user that reports/comments. A user that isn't logged in can still view the comments on a review, but they cannot report or add a comment. Below is an example of a review, with those buttons:

![change2](https://user-images.githubusercontent.com/25237716/117592891-6ac99400-b18e-11eb-80d9-a70a30ef8cb8.JPG)
