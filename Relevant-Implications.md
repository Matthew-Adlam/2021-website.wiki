# Relevant Implications

## Privacy/Security

Privacy is very important for this website. It collects a username and a password from the users upon signup. All passwords are hashed in the database, using the password_hash function. This is a hashed password example:

_y0$GC6q7IUtPI7QvQKHcdY5fORq/Lkk0pj.YEif2vyyWSR5.Tdd9TXFq_

This makes it a lot harder for people to steal each others passwords, and makes it harder on hackers or those with bad intentions. 

Another privacy feature is that you must make a strong password for my website. I considered a 'strong password' one that has at least one number, capital letter, lowercase letter and is at least 8 characters long. This is to ensure that people actually pick a strong password that is less likely to be guessed. I did not require for at least one special character due to keyboard inconsistencies. 

However, the password and username are user set, and no factors like an email, credit card details or a phone number are ever asked for. This means that even in the unlikely scenario of user details being leaked, no real damage will be done to the user.

The htmlspecialchars function prevents sql injection. SQL injection is something used by people in a form to inject code into the SQL. This could be javascript, html, etc. This is potentially dangerous for websites, as code could get into the database, or crash the website, or a similar harmful effect. However, I used the htmlspecialchars function to prevent any special characters like ';' or '(' being inputted, which ultimately prevents sql injection. An example of how this is used is shown below:

$variableName = htmlspecialchars(mysqli_real_escape_string($connectionName,$_POST['variableName']));

## Accessibility

The website is accessible for all devices of reasonable size (smallest size iPhone 5s, the smallest supported phone as of now, and as of the last 5 years). This is to ensure that everyone can access the website, no matter what device you are on. This is very important, especially in modern times, as a lot of people would use a phone to access a website as opposed to a laptop or a computer.
People who have some degree of colourblindness may be affected when viewing a website, so I minimalized the effect that colours have on my website. This is to ensure that those people still have a great viewing experience, and are able to access all parts of the website without being affected significantly. All browsers also seem to work fine on my website, and there does not seem to be any bugs or glitches.

## Functionality and End User

I have tested my website on multiple browsers, and there appears to be very minimal to no difference in performance, with Chrome being the best, but by an insignificant margin. I have tested for bugs and glitches, and I have not found any. There have been a few, that I have found, but that I have fixed, which a few of them will be highlighted on the [changes](https://github.com/Matthew-Adlam/2021-website/wiki/Changes) page.
The [audits](https://github.com/Matthew-Adlam/2021-website/wiki/Audits) page displays the ratings for this website, which includes performance, best practices, accessibility and SEO, which I think are appropriate.

I have had several users test my website, and I have implemented some of their small suggestions, such as a list of recommended books for the user, and adding shortcuts to log out and navigate the website for users. Overall, they were happy with the website, and felt it had everything that they needed the website to do. 

## Intellectual Property

Intellectual property includes licensing, trademarks, copyrights etc. On this website, I used some images that were not mine, for the background, the favicon and the images on home.php. Those images were free to use, and I made sure of it by making sure I sorted by the creative commons filter on google images, which shows only images licensed to be free to use. This website also uses the [apache 2.0 license](https://github.com/Matthew-Adlam/2021-website/blob/main/LICENSE), which is a free to use license that legally helps prevent unauthorized copyright.

All text on this website is written by me, or written by the users of this website. 

## Ethical/Social

I do not believe that there is a way that any social group can be misrepresented in this website. 
