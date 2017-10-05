<br><h1>Assignment 6</h1><br>
<h3><b>Name</b>: Sravanthi Gogadi<br><br>
    <b>Class Id </b>: 15</h3><br>
<h2> Task 6 </h2><p>
<b>Complete the following tasks with Ionic Framework</b><br><br>
1.Create an ionic application with a Home page having Mashup of at least Two Web Services(refer to the web services from the following link). One of them should be from the list of knowledge services and they should be different from the two services you used in your Lab 3 assignment. Application should have good UI/UX.<br><br>
2.Write at least 3 unit test cases related to your application.Useful Web Services (Restful APIs)https://docs.google.com/spreadsheets/d/1TmwAYdLE7tEHExg4UqhZ33HIc-D_quisqUslwdD4kCU/edit?ts=599da587#gid=1973386343(You may pick services from the list of the Web Services given or from any other Source)</p><br>
<h3><u>What is Ionic?</u></h3>
<p>Ionic is open source framework used for developing mobile applications. It provides tools and services for building mobile UI with native look and feel. Ionic framework needs native wrapper to be able to run on mobile devices.Ionic is front end HTML framework built on top of AngularJS and Cordova.
<h3><u>Software/Languages used</u></h3>
<p>Ionic,WebStorm,Brackets,Angular JS, HTML, CSS</p>
<h3><u>About Application</u></h3>
<p> This application allows the users to get the list of restaurants based on the city and performs the Sentiment Analysis for the review entered by the user to get the score. Here we use two api's one to get the restaurant information i.e (foursquare) and the other is alchemy api for Sentiment Analysis.</p>
<h3><u>Screenshots</u></h3>
<h4>Wireframes</h4>
<b>Login Page</b><br><br>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%206/Documentation/upwl.JPG"><br><br>
<b>Registration page</b><br><br>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%206/Documentation/upws.JPG"><br><br>
<b>Home page</b><br><br>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%206/Documentation/upho.JPG"><br><br>

<h3>Application Output</h3>
<p> The user is initially asked to login or register. If he is a new user then he has to enter his emailid and password.After that he is redirected to the home page.In this page we get the information of the nearby restaurants constrained to only four regarding the text entered in the search box. It also includes Sentiment Analysis where it get the review of the restaurant inputted by the user using the api and displays the review and score associated with it. All the function calls are done through the json format</p><br>
<b>WebView</b>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%206/Documentation/lab62.JPG"><br><br>
<b>MobileView</b><br><br>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%206/Documentation/lb6.JPG"><br><br>
<b>Login and Registration Pages</b><br><br>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%206/Documentation/saa.jpeg"><br><br>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%206/Documentation/lb64.jpg"><br><br>
<h3>TestCases</h3>
<p> I have included the test cases for three different cases where the user should enter all the details of the text boxes, authentication is required and the email field must be entered correctly to proceed further<br>

1.User login Verification with Null values.<br>
2.User login verification with invalid Email.<br>
3.User Registration verification with null values</p>
<br><br>
<b>User login Verification with Null values</b><br><br>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%206/Documentation/uplog.JPG"><br><br>
<b>User login verification with invalid Email</b><br><br>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%206/Documentation/uplog1.JPG"><br>
<b>User Registration verification with null values</b><br><br>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%206/Documentation/upreg.JPG"><br>
<h3>Link to source code:https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/tree/master/Lab%20Assignment%206/Source</h3>