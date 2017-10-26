# Assignment 9
<h3><b>Name</b>: Sravanthi Gogadi<br><br>
    <b>Class Id </b>: 15</h3><br>
<h2> Task 9 </h2><p>
1. Create REST services for CRUD operation in MongoDB for any oneof the below mentioned usecases:<br>
i) Use YELP node js API to fetch the review/restaurant/business data from YELP.Yelp API forNode.js(https://github.com/olalonde/node-yelp)<br>
ii) Use Four Square Api for getting the venues of particular location.<br>
2. Use this REST services and create Web Application which should have following features:<br>
 Page display the details according to selected use case<br>
 Provide options for update or delete data<br>
<h2>Application Screenshots</h2>
I have used the google places api to get the nearby restaurants and inserted the required attributes like name, address, rating and vicinity into the database. I have performed the CRUD operations on the data inserted in the mongoDB which include inserting the data, deleting the data, updating the data and retrieve the data.<br>
<h2>Home Page</h2>
In this page I have retrieved only 3 restaurants names along with their pricelevel, rating, address and mongodb id and displayed it in the tabular format where the retrieve operation is performed.<br><br>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%209/Documentation/t1.JPG"><br>
<h2>Before Update<h2>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%209/Documentation/t2.JPG">
<h2>After Update</h2>
After updating the second restaurant information the content in the table has been changed.Here the update operation is performed<br><br>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%209/Documentation/t3.JPG"><br>
<h2>Before delete</h2>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%209/Documentation/t4.JPG"><br>
<h2>After Delete</h2> 
Here the second restaurant with the mongodb id is deleted and the retrieved table is being updated.The DELETE operation is performed<br><br>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%209/Documentation/t5.JPG">
<h2>Mongo Database</h2>
This figure shows the inserted data in the Mongodb where the INSERT operationis successfully performed<br><br>
<img src="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/blob/master/Lab%20Assignment%209/Documentation/t7.JPG">
<br>
<a href="https://github.com/Sravanthi-Gogadi/CS5551_SRAVS_LabAssignments/tree/master/Lab%20Assignment%209/Source">Link to source code</a>