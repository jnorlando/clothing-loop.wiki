# QUICK TOUR
<p>The enumerated folders and files are those you're most likely to be working with. 
<br>And thus, it's a good idea to look at the files in each folder pertaining<br> 
to the issue you have elected to work on. They are listed in what would <br> 
roughly be, the ascending order, in a visualization. 
</p>


##  **BACKEND**
###  **clothing-loop/server/internal/**

<details>

<summary><b>models/<b></summary>

<p>
  <i>Files within the models folder, generally, correspond to tables in the SQL database.</i> <br>
  <i> For instance, models/user.go corresponds to the user table.</i><br>
  [[https://github.com/jnorlando/clothing-loop/blob/documentation/documentation/images/user_models_example.png|alt=users.go in /models]]
  <br>
  <i>Modifying the User struct will affect the columns of the user table in the database</i>.
</p>

</details>

<details>
<summary>
<b>controllers/<b>
</summary>
 <p>
  <i>The controllers folder contains files for your api call functions. <br>
  A majority directly relate back to a model.</i> <br>
  [[https://github.com/jnorlando/clothing-loop/blob/documentation/documentation/images/user_controllers_example.png|alt=controllers/user.go]]
 </p>
</details>

<details>
<summary><b>server.go<b></summary>
 <p>
  <i>Server.go contains api routes which are used on the frontend</i> <br>
  [[https://github.com/jnorlando/clothing-loop/blob/documentation/documentation/images/user_purge_server_go_example.png|alt=server.go]]

 </p>
</details>

<br>

### CORE COMPETENCIES

* [GoLang](https://golangdocs.com/)
* [SQL](https://www.sqltutorial.org/)
* [GORM](https://gorm.io/)
* [gin-gonic](https://gin-gonic.com/docs/)
* [JSON](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON)


## **FRONTEND**

### **clothing-loop/frontend/src/**

<details>
<summary><b>api/</b></summary>
<p>
 <i> api/ typescript files contain the react functions which correspond to your api calls, </i>
 <br>
 [[https://github.com/jnorlando/clothing-loop/blob/documentation/documentation/images/api_usersts.png|alt=api/user.ts]]
 <br>
 <i> as well as the file types.ts which corresponds to the values to be used from the /models files.</i>
 [[https://github.com/jnorlando/clothing-loop/blob/documentation/documentation/images/typests.png |alt=api/types.ts]]
</p>
</details>

<details>
<summary><b>components/</b></summary>
 <p><i>components/ files are react components which act as reusable elements, to be added to webpages.</i></p>
</details>

<details>
<summary><b>pages/</b></summary>
<p><i>The webpages themselves.</i><p>
[[https://github.com/jnorlando/clothing-loop/blob/documentation/documentation/images/admindash.png|alt=pages/admindashboard]]
<br>
</details>

<details>
<summary><b>providers/</b></summary>
<p><i>providers/ files are more varied, but have a similar function as components/ files. <br>
   Toast provides the pop up u.i functionality.</i></p>
   [[https://github.com/jnorlando/clothing-loop/blob/documentation/documentation/images/toast.png|alt=providers/toast]]
</details>

<br>

### CORE COMPETENCIES 


* [REACT](https://reactjs.org/docs/getting-started.html)
* [JAVASCRIPT](https://developer.mozilla.org/en-US/docs/Web/javascript)
* [AXIOS](https://axios-http.com/docs/api_intro)
