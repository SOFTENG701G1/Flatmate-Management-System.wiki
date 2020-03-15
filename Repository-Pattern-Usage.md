The repository pattern as defined by Martin Fowler:

> A Repository mediates between the domain and data mapping layers, acting like an in-memory domain object collection. Client objects construct query specifications declaratively and submit them to Repository for satisfaction. Objects can be added to and removed from the Repository, as they can from a simple collection of objects, and the mapping code encapsulated by the Repository will carry out the appropriate operations behind the scenes. Conceptually, a Repository encapsulates the set of objects persisted in a data store and the operations performed over them, providing a more object-oriented view of the persistence layer. Repository also supports the objective of achieving a clean separation and one-way dependency between the domain and data mapping layers.

### Benefits:
* Your business logic can be unit tested without data-access logic (through DI)
* The database access code can be reused (EFRepository)
* Provides abstraction layer between controller and database context

### Sequence of calls:

* Controller -> Repository -> EF Core -> SQL Server

### Architecture:

We have a repository interface so if we plan to have other ORM's besides EF Core, it contains all the base CRUD operations

![image](https://user-images.githubusercontent.com/42757966/76711283-76c8ea00-6773-11ea-8f72-34299aea889a.png)

We have an abstract class called EfRepository that contains all base logic for accessing the database, other repositories can inherit this class to override its functionality.

![image](https://user-images.githubusercontent.com/42757966/76711363-446bbc80-6774-11ea-8d63-70bdf809a347.png)

An abstract BaseController is created so that future controllers will not have to have instantiate the repositories. It will also provide base CRUD operations to every entity that has a relevant controller.
![image](https://user-images.githubusercontent.com/42757966/76711489-69acfa80-6775-11ea-952e-480e5744be9a.png)

Repositories are injected inside the specific entity controller, which make the calls to the database. This is to avoid the controller having data-access logic. 

![image](https://user-images.githubusercontent.com/42757966/76711436-d4116b00-6774-11ea-81c2-28610f8534ac.png)

Finally, the repositories have to be added to the scope in the StartUp for the DI to work.

![image](https://user-images.githubusercontent.com/42757966/76711459-25215f00-6775-11ea-9563-8514b9fdb5c0.png)




