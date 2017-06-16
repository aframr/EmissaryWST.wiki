This page will help you install Nightwatch, Selenium, and Sauce Labs and get them running e2e test both locally and on the cloud. 

1. Install Nightwatch from: http://nightwatchjs.org/
 - Make sure you have the latest version of Node.js installed. 
 - From the Nightwatch home page, navigate to Getting Started and follow instructions to install Nightwatch and downloading
    the latest version of Selenium. 
2. Place the latest version of Selenium in your /bin folder. 
3. For Selenium testing, download the web browser drivers for each web browser you want to test with. 
 - These drivers can be downloaded from Nightwatch's Getting Started page.
 - Place these drivers in the /bin folder. 
4. Use the nightwatch.js, nightwatch.json, and nightwatch_ch.json as reference for setting up local testing using Selenium. 
5. Use the .travis.yml as a reference for setting up Sauce Labs
6. When setting up Sauce Labs, create an account and use your credentials to link your Sauce Labs to Travis CI. 
7. You can run Nightwatch locally by typing in 'node nightwatch.js' at the command line. 
8. You can run it on the cloud by pushing to github and letting the Travis Build run to completion.

References:
https://medium.com/@mikaelberg/zero-to-hero-with-end-to-end-tests-using-nightwatch-saucelabs-and-travis-e932c8deb695
https://stackoverflow.com/questions/36137270/how-to-use-saucelabs-with-nightwatch
https://docs.travis-ci.com/user/sauce-connect/

