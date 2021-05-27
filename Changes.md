# Some Changes, with some screenshots and explanations

## Adding Strong Password Checker

This is a bit of a disputed change among users, and I have received some negative comments about it, saying it is too much of a pain to sign up. I added it to avoid people being 'lazy' with their passwords, and using very weak passwords such as '1234' or 'password', that are very weak passwords. However, I believe it is for the greater good, as with it, there is less chance of people with bad intentions getting into other peoples accounts.

![change3](https://user-images.githubusercontent.com/25237716/117612443-5058e000-b1b9-11eb-8993-05e849ac96ed.JPG)

## Adding a search bar

A search bar is always useful, to narrow down the searches for a particular query. This is especially useful if a user knows what book they want to search for, say 'The Hunger Games' and all reviews with The Hunger Games in the title will be displayed. The search bar helps users find what they need quicker, also helping the usability heuristic, as this makes it easier on the user. The search bar displays all book names, authors and genres matching the search query.

![change4](https://user-images.githubusercontent.com/25237716/117612718-c8270a80-b1b9-11eb-9171-3efad13f7b8f.JPG)

## Logout Glitch

The logout glitch with logout.php and session destroy was an interesting glitch. How I had the page originally was that I had it redirect you to logout.php with the message "You have been logged out." However, this caused a glitch to actually not log you out. Adding session_start(); before it didn't help either. The solution was redirecting you to logout.php, where the session is destroyed, and then redirecting you to login.php. The user doesn't even see the redirect to logout.php, they just see it going back to login.php.

## Overlapping comments - Bug Fix

As per this screenshot, the comments for a given review overlapped:

![before1](https://user-images.githubusercontent.com/25237716/117216288-9decea00-ae53-11eb-94d5-cd1c4f743da7.JPG)

This is an obvious bug, and needed to be fixed. After too long of trying to fix the problem, I finally found the solution, by shifting some div elements, as shown below:

![after1](https://user-images.githubusercontent.com/25237716/117216499-fae8a000-ae53-11eb-8f41-d1dc62c997f1.JPG)

This makes it look a lot nicer, and separates everything nicely, in coordination with browse.php as well.

## Adding reporting and commenting

I developed a reporting and commenting feature, where you can add comments to a review, and report it if a user deems it inappropriate. However, both reporting and commenting require an account, as my code registers the user that reports/comments. A user that isn't logged in can still view the comments on a review, but they cannot report or add a comment. Below is an example of a review, with those buttons:

![change2](https://user-images.githubusercontent.com/25237716/117592891-6ac99400-b18e-11eb-80d9-a70a30ef8cb8.JPG)

## Random Ordering of reviews on browse.php

I made the reviews on browse.php order randomly, unless the user searches for a specific query. This is so that certain reviews do not stay 'stuck at the bottom' the whole time, they are actually interacted with, which makes sure people see all the reviews. The exception to this is when the user searches for a review, which will display the book name, author or genre matching the search query.

![change5](https://user-images.githubusercontent.com/25237716/117615051-4f29b200-b1bd-11eb-99c9-2f4da9c76ce8.JPG)

## Admin 

I implemented an admin feature in my website. This was to comply with the assessment standard, because I did not think an admin feature was necessary, because I can just use phpmyadmin. However, the assessment standard required the admin feature to do something on the website that the regular user could not do. So, I made a feature that the admin can delete reviews. When the admin logs in, instead of redirecting them to the user home page, they get redirected to the admin page, shown below. The primary purpose of this would be to monitor reviews, looking for inappropriate or offensive reviews. If the delete button is clicked, the admin will need to press the delete button for that review again, in order to delete it.

![change6](https://user-images.githubusercontent.com/25237716/118731065-b0701600-b88c-11eb-83d2-1a9061d3c055.JPG)

## Confirm Password

Adding a confirm password was a change that was beneficial for this website. The confirm password does not let the user sign up if their passwords do not match. This is a change that helps to prevent users immediately forgetting their password, or signing up with the wrong password. The user feedback on this change was beneficial, as one user claimed that they nearly signed up with the wrong password(put it in the password slot) but typed it correctly in the confirm password, so without the confirm password, they would have signed up with the wrong password.

![change7](https://user-images.githubusercontent.com/25237716/119577937-aeb7cc80-be0f-11eb-9209-f83549a32b1f.JPG)

## User suggested changes

Some changes were suggested by some of the users of my website, some of which I implemented, and I will mention here One user suggested I should change the text on browse.php from 'Search for reviews made by our users!' to 'Search for reviews made by our members!' to give the website a more 'homely' feel. That same user also suggested that I should make a 'recommended books for you' feature on home.php. I did this, using the algorithim that books that people enjoyed would be more likely for other people to enjoy too. An example of this is shown below:

![change8](https://user-images.githubusercontent.com/25237716/119740998-f9e9e200-bed8-11eb-9046-63fb4931be5a.JPG)

Another suggested change by this user was that I specified the rating system on comment.php and review.php, to make the user aware of the rating system. I thought most people would know it, but I implemented the change, because not all users know the widely known rating system.

![change9](https://user-images.githubusercontent.com/25237716/119741261-754b9380-bed9-11eb-84a4-d22e48de40b1.JPG)

Another change suggested by some users was that I added more navigation between pages, eg. I made it easier for people to navigate through the website, with more links back to previous pages. This is a beneficial change, for less experienced users who are less familiar with using websites. A shortcut to log out, and another link to go back to home on review.php were two of the links I added.

![change10](https://user-images.githubusercontent.com/25237716/119750371-4212ff80-beed-11eb-9c28-21cb9c71119f.JPG)

Those were some of the changes the users of this website suggested and I took most of these on board.