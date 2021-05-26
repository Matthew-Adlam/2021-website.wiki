# Relevant Implications

## Privacy/Security

Privacy is very important for this website. It collects a username and a password from the users upon signup. The username is displayed to all users of the website, so it is not secure, which is why all the security revolves around the password. All passwords are hashed in the database, using the password_hash function. This is an example of a hashed password:

_y0$GC6q7IUtPI7QvQKHcdY5fORq/Lkk0pj.YEif2vyyWSR5.Tdd9TXFq_

This makes it a lot harder for people to steal each others passwords, and makes it harder on hackers or those with bad intentions. 

Another privacy feature is that you must make a strong password for my website. I considered a 'strong password' one that has at least one number, capital letter, lowercase letter and is at least 8 characters long. This is to ensure that people actually pick a strong password that is less likely to be guessed. I did not require for at least one special character due to keyboard inconsistencies. 

However, the password and username are user set, and no factors like an email, credit card details or a phone number are ever asked for. This means that even in the unlikely scenario of user details being leaked, no real damage will be done to the user, unless they have used their username + password combination on several websites, which is out of my control. The usernames are user set, so users can choose what username they want, which is why the username is not the security feature here. It assumes the users have common sense and do not leak personal details in their username(beyond about their first name). Also, the hashed password feature prevents the passwords from being retrieved in the event of a breach/leak, as hashing is designed to be one way, so it is very hard to get the passwords.

The htmlspecialchars function prevents sql injection. SQL injection is something used by people in a form to inject code into the SQL. This could be javascript, html, etc. This is potentially dangerous for websites, as code could get into the database, or crash the website, or a similar harmful effect. However, I used the htmlspecialchars function to prevent any special characters like ';' or '(' being inputted, which ultimately prevents sql injection. An example of how this is used is shown below:

$variableName = htmlspecialchars(mysqli_real_escape_string($connectionName,$_POST['variableName']));

This 'cleans' the string, and makes people unable to input SQL code into the $variableName variable. 

The admin feature is protected with sessions and user input. It needs to be protected in this way as some of the admin features could be abused by the average user. Only those users who know the admin login and password can access the admin through signup. Even those people who want to be sneaky and modify the url cannot get in, as users who are not logged into admin will just get redirected to login.php, even if they try change the url to access the admin page.

## Accessibility

The website is accessible for all devices of reasonable size (smallest size iPhone 5/SE, the smallest supported phone as of now(although the 5 is unsupported, so its unlikely for users to have one), and as of the last 5 years). This is to ensure that everyone can access the website, no matter what device you are on. This is very important, especially in modern times, as a lot of people would use a phone to access a website as opposed to a laptop or a computer.
People who have some degree of colourblindness may be affected when viewing a website, so I minimalized the effect that colours have on my website. This is to ensure that those people still have a great viewing experience, and are able to access all parts of the website without being affected significantly. All browsers also seem to work fine on my website, and there does not seem to be any bugs or glitches.

## Functionality and End User

I have tested my website on multiple browsers, and there appears to be very minimal to no difference in performance, with Chrome being the best, but by an insignificant margin. I have tested for bugs and glitches, and I have not found any. There have been a few, that I have found, but that I have fixed, which a few of them will be highlighted on the [changes](https://github.com/Matthew-Adlam/2021-website/wiki/Changes) page.
The [audits](https://github.com/Matthew-Adlam/2021-website/wiki/Audits) page displays the ratings for this website, which includes performance, best practices, accessibility and SEO, which I think are appropriate.

I have had several users test my website, and I have implemented some of their small suggestions, such as a list of recommended books for the user, and adding shortcuts to log out and navigate the website for users. Overall, they were happy with the website, and felt it had everything that they needed the website to do. I am also happy with the outcome of my website, as I have felt that I met most of my [initial ideas](https://github.com/Matthew-Adlam/2021-website/wiki/Initial-Ideas), and that I followed the assessment specifications while meeting the needs and requests of the users of the website. 

## Intellectual Property

Intellectual property includes licensing, trademarks, copyrights etc. On this website, I used some images that were not mine, for the background, the favicon and the images on home.php. Those images mentioned previously were free to use, and I made sure of it by making sure I sorted by the creative commons filter on google images, which shows only images licensed to be free to use. This website also uses the [apache 2.0 license](https://github.com/Matthew-Adlam/2021-website/blob/main/LICENSE), which is a free to use license that legally helps prevent unauthorized copyright.

All text on this website is written by me, or written by the users of this website. 

## Ethical/Social

I do not believe that there are many ways that any social group(gender, race, ethnicity, etc.) can be misrepresented in this website. I believe that no text that I have written misrepresents, or should harm any social group on the website. I did not write anything on the website with the intention to harm or offend anyone. However, there is the risk that the users of the website could. Since my website relies heavily on the users and the community, there is the chance that some of the users of the website can enter potentially offensive or harmful information. However, the admin and the report features help to eliminate this, as more inappropriate entries can be flagged down more quickly.
