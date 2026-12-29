## AMA Questions and Answers

### 1. What is the difference between `get()` and `filter()` in Django ORM?
`get()` returns exactly one object. It raises `DoesNotExist` if nothing matches and `MultipleObjectsReturned` if more than one matches.
`filter()` returns a QuerySet with zero or more objects and doesn't raise an error when nothing matches.

### 2. What is the `get_or_create()` method in Django?
It looks for an object matching the given values and creates it if it doesn't exist. It returns a tuple `(object, created)`, where `created` is `True` only for a new object.

### 3. What is the difference between frontend and backend development?
Frontend is the part users see and interact with, usually built with HTML, CSS and JavaScript. Backend runs on the server and handles business logic, databases, authentication and APIs, using tools such as Django.

### 4. What is the full form of ORM?
Object-Relational Mapping (or Object-Relational Mapper). It lets you work with database tables through classes and objects, so you can do most queries without writing SQL.(to convert and validate data)


### 5. What is Django REST Framework (DRF)?
A toolkit built on Django for creating Web APIs. It provides serializers and many built properties like  API views, viewsets, routers, authentication and permissions.


### 6. What is the purpose of the `urls.py` file in Django?
It maps URL paths to views. When a request arrives, Django checks the patterns in order and calls the view for the first match. The project's `urls.py` can include each app's URLs using `include()`.

### 7. What is namespacing in Django?
A way to group URL names by app so that names from different apps don't clash. You set `app_name = "ipl"` in the app's `urls.py` and refer to a route as `ipl:route_name`.

### 8. What is a view in Django?
A function or class that receives a web request, runs the required logic and returns a response, such as an HTML page, JSON or a redirect.

### 9. What is middleware in Django?
A layer of code that processes requests before they reach the view and responses before they reach the client. It handles common tasks such as security, sessions, authentication and CSRF protection.

### 10. What is a database transaction?
A group of database operations treated as a single unit. It is either committed (saved) or rolled back (undone). In a money transfer, both the debit and the credit must happen together.

### 11. What is the `annotate()` function in Django ORM?
It adds a calculated value, such as a count, sum or average, to each object or group in a QuerySet. Used after `values()`, it usually groups the results, like `GROUP BY` in SQL. Nothing is saved to the database.

### 12. How do we register an app in a Django project?
Add the app name (such as `"ipl"`) or its config class (such as `"ipl.apps.IplConfig"`) to `INSTALLED_APPS` in `settings.py`. Django can then find its models, migrations, templates and commands.

### 13. What is an `F()` expression in Django ORM?
A reference to a field's value in the database, used to compare or calculate without first loading it into Python. For example, `update(votes=F("votes") + 1)` avoids lost updates when users vote at the same time.

### 14. What is atomicity in database transactions?
The rule that all operations in a transaction succeed, or none of them take effect. In Django, `transaction.atomic()` provides this.

### 15. What is the `SECRET_KEY` in Django?
A secret value used for cryptographic signing, such as sessions and password reset tokens. Keep it out of public repositories, and load it from an environment variable in production.