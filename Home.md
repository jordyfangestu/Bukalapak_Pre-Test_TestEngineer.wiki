Basic Programming
1. What is the data-type usually used in arithmetic operation?

Data-type that usually used in arithmetic operation is INT, DOUBLE


2. What is the data-type usually used in word and character?

Data-type that usually used in arithmetic operation is CHAR, VARCHAR, STRING


3. What is the output of code below

The ouput of int a = 100+3*5-10/5 ;
= 13


4. What is the output of code below

Int a =0;
For (int i=0;i<6;++i){
	a=a+2;
}
(a/6)
= 
Int i = 0 -> a =2 
Int i =1 -> a =4 
Int i = 2 -> a =6
Int i = 3 -> a = 8
Int i = 4 -> a =10
Int i = 5 -> a = 12
The output of (a/6) is 2



5. What is the output of code below

The output is : 
= 3566GoldenStreetMiami

 

Flaky Test



1. What is a flaky test?

A flaky test is a test that both passes and fails periodically without any code changes. Flaky tests are definitely annoying but they can also be quite costly since they often require engineers to retrigger entire builds on CI and often waste a lot of time waiting for new builds to complete successfully.
But the real cost of test flakiness is a lack of confidence in your tests. The picture you see above tells this story! If you don’t have confidence in your tests then you are in no better position than a team that has zero tests. Flaky tests will significantly impact your ability to confidently continuously deliver.


2. An element in a website is using ajax/javascript to show the data (processed as asynchronous). What do you do to test that element?

If we are testing a web that using ajak/javascript and processed as the asynchronous. Firstly we need to check and test asynchronous behavior of the page. When we check such test cases processed as asynchronous, we should take into account the fact that the object will not appear on the page immediately and we do not know the exact moment it will appear. We need to set the test script should wait for some elements to change instead of waiting for a new page to load. On the other hand, the tests should not last too long.  The Use of Thread.sleep () can greatly increase the testing time. Implicit waits work on the WebDriver side of the browser. They allow you to specify a timeout period to search for items. They work best for simple pages. Require nearly no additional code. Selenium explicit waits work on the side of the test code and are linked to a programming language. In javascript, they are implemented as the classes WebDriverWait and FluentWait. It is not recommended to use both explicit and implicit waits at the same time. This can cause unpredictable testing times and specific bugs.
The difference between FluentWait and WebDriverWait is that WebDriverWait is used specifically for WebDriver including giving more detailed error messages. Expected Conditions contains a collection of popular conditions for implicit waits. The Wait interface can be realized by means of third-party libraries, thus enhancing the functionality of explicit waits.

3. A website page can only be accessed with CAPTCHA. How do you test that page?

First we'll need to investigate how the plugin is integrated into the actual page, look at what's involved in the actual deployment of a typical captcha plugin. We can check how the plugin is implemented, by look at the actual code by using the Inspect function that available in browser.We can see that the plugin is contained within an iframe, which makes interacting with it a bit more complicated for most automation tools.
For Flood Element we can use the identification properties so it can recognise the iframe and interact with any objects within it. We declare the iframe object and identify it from a unique part of the url. Then we can access the captcha checkbox object that is required to be interacted with. Once again, we can get the properties of this object from the code itself. The object can be accessed and selected with this some step in code. Firstly, we need to get the css locator for the checkbox object. Next, we need to wait for the checknox object within the iframe. After that, we can click on the captcha checkbox. After all the step done, we should see the captcha checkbox being checked successfully.
