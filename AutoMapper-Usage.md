A mapper was needed to prevent cyclic references when having certain API calls (getAll).  
AutoMapper was chosen as it is one of the most popular mapping applications in C#, and saves time when mapping to dissimilar types. 

### Benefits:

* Reduces duplicate code
* Saves time writing boilerplate mapping classes
* Easy to use

### Implementation:

* Add AutoMapper reference in StartUp.cs

![image](https://user-images.githubusercontent.com/42757966/76712965-23aa6380-6782-11ea-815e-ee14e084fc26.png)

* Create mappings in a mapping class, mapping from model to DTO and DTO to model.

![image](https://user-images.githubusercontent.com/42757966/76712977-3b81e780-6782-11ea-9837-a73dc7d914b6.png)

* Inject mapper to relevant controller classes

![image](https://user-images.githubusercontent.com/42757966/76712992-666c3b80-6782-11ea-87d9-6d1992db70a9.png)

* When returning an object, return the DTO by using the mapping class we created as shown below.

![image](https://user-images.githubusercontent.com/42757966/76712999-80a61980-6782-11ea-8e4e-8739c548e6c7.png)




