# Assignment 8
<h3><b>Name</b>: Sravanthi Gogadi<br><br>
    <b>Class Id </b>: 15</h3><br>
<h2> Task 8 </h2><p>
Using Node.js Express Framework<br><br>
<B> Complete the following tasks</B><br><br>
1. Create a Private REST service that is Mashup of at least two public REST services suitable for your project. Choose one from "Knowledge Services" category and one from "Useful Web Services" category from the page <br><br><b>https://docs.google.com/spreadsheets/d/1TmwAYdLE7tEHExg4UqhZ33HIc-D_quisqUslwdD4kCU/edit?ts=599da587#gid=1973386343</b><br><br>Explain how the web service would be useful for your project in the wiki page.<br><br>
2. Use this private web service in your web/mobile/hybrid application<br><br>
3. Try to use a different web service and create some good use case <br><br>
4. Application should have good UI/UX.<br><br>
<h2>Application screenshots and description</h2><br>
I have used the uclassify api from the list of Knowledge services to perform the gender analysis for the reviews obtained from the shopping api. Here I have mashed up the Two REST services Google places api and uclassify api in order to get the nearest shopping malls available nearby and later performing the gender analysis for the reviews where the api displays whether the review is given by a male or a female. I used it for my project so as to know the gender attractive shopping malls available which would help me to filter the shopping malls based on gender interests.<br>
<h3>Home Screen</h3>
 In this screen I have used the google api to display the nearby shopping malls available along with the type. The type object mainly specifies what the shopping mall is according to the information in the api.
<h3> Browser view</h3>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment8/Documentation/lab82.JPG">
<h3> Mobile view </h3><br>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment8/Documentation/lab85.JPG">
<h3>Get malls details and reviews</h3>
Here the malls information are displayed along with the reviews for which the gender analysis in done for the text included.
<h3>Browser view</h3>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment8/Documentation/lab83.JPG"><br>
<h3> Mobile view </h3>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment8/Documentation/lab84.JPG"><br>
<h3>JSON file</h3>
 The json file through which I can access the required places nearby by using the google places api. I have deployed it in the node js framework.<br><br>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment8/Documentation/lab81.JPG"><br><br>
<a href src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/tree/master/Lab%20Assignment8/Source">Link to Source code</a>