# Django Technical papers


## What is `settings.py`?

`settings.py` is the main configuration file of a Django project. It contains the settings Django needs to run the project, such as installed applications, middleware, database configuration,templates, static files, time zone, and security options.

For example, when I add a new Django application, I usually register it
in `INSTALLED_APPS` so Django can recognize it.

## What is `SECRET_KEY`?

The `SECRET_KEY` is a private value Django uses for cryptographic
signing. Django uses it in security-related features such as signed
cookies, password-reset tokens, and other signed data.

We should keep this key private because exposing it can weaken the
security of the project. In a real project, I should load it from an
environment variable instead of committing it to Git.

``` python
import os

SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
```


## What are the default Django applications?

Django includes built-in applications that provide common functionality.
They are usually listed in `INSTALLED_APPS`.

``` python
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
]
```
- **`django.contrib.admin`:** Gives you a ready-made web dashboard to create, edit, and delete database records once you register your models.
- **`django.contrib.auth`:** Handles user accounts, password hashing, login/logout helpers, groups, and permissions.
- **`django.contrib.contenttypes`:** Tracks every model installed in your project so features like permissions and generic relations can point to any model.
- **`django.contrib.sessions`:** Stores per-visitor session data across requests (and relies on your `SECRET_KEY` to sign session cookies when using cookie-based sessions or auth hashes).
- **`django.contrib.messages`:** Lets you show one-time flash notifications (such as "Profile saved") on the next page load.
- **`django.contrib.staticfiles`:** Finds and collects CSS, JavaScript, and image files from each app into one place for serving.


## What is middleware?

Middleware is a processing layer between the web server and
Django view. It can inspect or modify an incoming request before the view runs, and it can inspect or modify the response before it is sent back.

A request-response flow is:

1.  A browser sends an HTTP request.
2.  Django passes the request through middleware in order.
3.  The matching view runs.
4.  The response passes back through middleware in reverse order.
5.  Django sends the response to the browser.

Middleware is useful for cross-cutting tasks that apply to many views,
such as security checks, sessions, authentication, and request logging.

### How is middleware is working ?

Django middleware is commonly written as a class with `__init__()` and `__call__()` methods. 
Django also supports hooks such as `process_view()`,`process_exception()`, and
`process_template_response()`.

-   `__init__()` runs when Django creates the middleware instance.
-   `__call__()` receives a request, calls the next layer, and receives
    a response.
-   `process_view()` can run just before a view is called.
-   `process_exception()` can handle exceptions raised by a view.
-   `process_template_response()` can modify a template response before it is rendered.


## built-in middleware

The exact middleware list can vary by Django version and project
configuration. Common middleware includes:

- **Security (`SecurityMiddleware`):** Enforces HTTPS redirects and adds browser safety headers.
- **Sessions (`SessionMiddleware`):** Loads and saves per-visitor session data on `request.session`.
- **Common URL rules (`CommonMiddleware`):** Handles conveniences like appending trailing slashes (`APPEND_SLASH`) and blocking disallowed user agents.
- **CSRF protection (`CsrfViewMiddleware`):** Verifies secret tokens on state-changing requests like `POST` forms.
- **Authentication (`AuthenticationMiddleware`):** Attaches `request.user` to each incoming request using the active session.
- **Flash messages (`MessageMiddleware`):** Enables one-time cookie- or session-backed notifications across redirects.
- **Clickjacking protection (`XFrameOptionsMiddleware`):** Adds the `X-Frame-Options` header to responses.

## What is CSRF?

CSRF stands for Cross-Site Request Forgery. It is an attack in which a malicious website attempts to make a user's browser send an unwanted request to another website where the user is already authenticated.

For example, if I  logged in to a website, an attacker may try to trick my browser into submitting an action that I did not intend.

Django provides `CsrfViewMiddleware` to help protect unsafe requests (`POST`, `PUT`, `PATCH`, `DELETE`). In a normal Django `POST` form, we include the CSRF token to template tag:

```html
<form method="post">
    {% csrf_token %}
    <button type="submit">Vote</button>
</form>
```

`{% csrf_token %}` renders a hidden `csrfmiddlewaretoken` input. Django compares that value (or the `X-CSRFToken` header in JavaScript `fetch()` requests) against the `csrftoken` cookie. Because another site cannot read that token, forged requests fail with `403 Forbidden`.

## What is XSS?

XSS stands for Cross-Site Scripting. It happens when an application allows untrusted user input to blend into a web page and run as code inside another visitor's browser.

### 1. Django's Default Auto-Escaping

Django templates automatically convert five special HTML characters (`<`, `>`, `'`, `"`, and `&`) into harmless text when displaying variables:

```html
<p>{{ question.question_text }}</p>
```


### 2. Two Edge Cases Auto-Escaping Misses

Because auto-escaping only replaces those five characters, input that avoids them passes through unchanged:

- **Unquoted HTML attributes:** Writing `<input type="text" value={{ user_input }}>` without quotes lets a space break out of `value`, so `hello onfocus=alert(1) autofocus` adds new HTML attributes.
- **`javascript:` links:** Writing `<a href="{{ user_url }}">Visit site</a>` allows `javascript:alert(1)` to run JavaScript when clicked, even inside quotes.

### 3. How to Protect Against Them

- **Always wrap HTML attributes in double quotes:**

```html
<input type="text" value="{{ user_input }}">
```

- **Restrict user-submitted URLs to `http` and `https`:**

```python
from django import forms
from django.core.validators import URLValidator


class ProfileForm(forms.Form):
    website = forms.URLField(
        validators=[URLValidator(schemes=["http", "https"])]
    )
```

- **Add a browser-side backup layer:** Optionally enable `ContentSecurityPolicyMiddleware` to restrict which scripts the browser is allowed to execute.

## What is Clickjacking?

Clickjacking is an attack where a malicious website hides your page inside an invisible frame (`<iframe>`) under fake buttons, tricking a user into clicking actions they did not intend.

Django's `XFrameOptionsMiddleware` adds the `X-Frame-Options` HTTP header to stop other websites from framing your pages:

```python
X_FRAME_OPTIONS = "DENY"  # Default: blocks all framing (use "SAMEORIGIN" for your own site)
```

Keep `DENY` unless your app needs framing. If only one view should be framed, use `@xframe_options_sameorigin` or `@xframe_options_exempt` on that view instead of loosening the whole site.

## Other important Django security protections

- **HTTPS:** HTTPS encrypts traffic between the browser and server. Set `SECURE_SSL_REDIRECT = True` in production (once TLS is configured) so HTTP requests redirect to HTTPS.
- **Secure cookies:** Set `SESSION_COOKIE_SECURE = True` and `CSRF_COOKIE_SECURE = True` so browsers only send those cookies over HTTPS.
- **HSTS:** HTTP Strict Transport Security (`SECURE_HSTS_SECONDS`) tells browsers to use HTTPS automatically on future visits. Start with a small value (such as `3600` seconds) only after HTTPS is confirmed working, because browsers cache it and refuse plain HTTP until it expires.
- **Host validation:** `ALLOWED_HOSTS` lists the exact domain names Django accepts in the HTTP `Host` header, preventing Host header poisoning when `DEBUG = False`.
- **SQL injection protection:** Django's ORM uses parameterized queries by default, keeping user values separate from SQL commands. Avoid building SQL strings with f-strings or `+` concatenation on untrusted input.
- **Password storage:** Django hashes passwords (using PBKDF2 by default, with optional Argon2 or bcrypt hashers) and never stores plain-text passwords.
- **File uploads:** Check file size and real file content (not just the filename extension), and serve user uploads from a separate domain or object storage so uploaded files cannot run scripts on your main origin.

## What is WSGI?

WSGI stands for Web Server Gateway Interface. It is a standard interface between a Python web application and a synchronous web server.

In my Django project, `wsgi.py` exposes the WSGI callable as `application` (via `get_wsgi_application()`). A WSGI server such as Gunicorn loads it (`gunicorn myproject.wsgi:application`) and passes requests to Django.

A simplified flow is:

1. The browser sends a request.
2. The web server / reverse proxy (such as Nginx) receives it.
3. The WSGI server (such as Gunicorn) passes the request to Django's `application`.
4. Django processes the request and returns a response.
5. The response travels back through Gunicorn and Nginx to the browser.

WSGI handles synchronous request-response cycles. ASGI (`asgi.py`) is the newer interface that also supports asynchronous views and long-lived protocols such as WebSockets.
the

------------------------------------------------------------------------


## What is a Django model?

A Django model is a Python class that maps to a database table, with each attribute defining a column.

```python
from django.db import models

class Question(models.Model):
    question_text = models.CharField(max_length=200)
    pub_date = models.DateTimeField("date published")

class Choice(models.Model):
    question = models.ForeignKey(Question, on_delete=models.CASCADE)
    choice_text = models.CharField(max_length=200)
    votes = models.IntegerField(default=0)
```

##  What is `on_delete=models.CASCADE`?

`on_delete` decides what happens to child rows when the parent row is deleted. With `CASCADE`, deleting a `Question` also deletes all of its `Choice` rows so none are left orphaned.

| Option | Meaning |
| :--- | :--- |
| `CASCADE` | Deletes related rows too |
| `PROTECT` | Blocks deletion with `ProtectedError` if related rows exist |
| `RESTRICT` | Blocks deletion unless the related rows are also being deleted in the same cascade |
| `SET_NULL` | Sets the column to `NULL` (needs `null=True`) |
| `SET_DEFAULT` | Resets the column to its `default` value |
| `SET(value)` | Sets the column to a given value or function result |
| `DO_NOTHING` | Leaves it alone (can trigger a database error) |

## Common Django model fields

| Field | Purpose | Example |
| :--- | :--- | :--- |
| `CharField` | Short text (needs `max_length`) | Question title |
| `TextField` | Long text | Description |
| `IntegerField` | Whole numbers | Vote count |
| `BooleanField` | `True` / `False` | Is active |
| `DateField` | Date only | Birth date |
| `DateTimeField` | Date and time | Published date |
| `EmailField` | Email text with format check | Email address |
| `URLField` | Web link with URL check | Website |
| `FloatField` | Approximate decimals | Measurement |
| `DecimalField` | Exact fixed-point decimals | Price |
| `ForeignKey` | Many-to-one link | Many choices → one question |
| `OneToOneField` | One-to-one link | One profile ↔ one user |
| `ManyToManyField` | Many-to-many link | Students ↔ courses |
| `FileField` | Path to an uploaded file | Document |
| `ImageField` | Path to an uploaded image | Profile photo |


## Important field options

``` python
name = models.CharField(
    max_length=100,
    null=False,
    blank=False,
    unique=True,
    default="Unknown"
)
```

-   `max_length`: Maximum allowed length for fields that support it.
-   `null`: Controls whether the database column can store SQL `NULL`.
-   `blank`: Controls whether the field is allowed to be empty during validation.
-   `unique`: Requires values to be unique in the database.
-   `default`: Supplies a default value when one is not provided.
-   `primary_key`: Marks a field as the model's primary key.
-   `db_index`: Requests a database index for the field.

## What are validators?

Validators are callables (functions or classes) that check whether a value meets a rule. If the value is invalid, a validator raises `ValidationError`.

For example, I can make sure a vote count is not negative:

```python
from django.core.validators import MinValueValidator
from django.db import models

votes = models.IntegerField(
    default=0,
    validators=[MinValueValidator(0)],
)
```

### Common validators

| Validator | Purpose |
| :--- | :--- |
| `MinValueValidator` | Checks that a number is not below a minimum. |
| `MaxValueValidator` | Checks that a number is not above a maximum. |
| `MinLengthValidator` | Checks minimum text length. |
| `MaxLengthValidator` | Checks maximum text length. |
| `EmailValidator` | Checks email format. |
| `URLValidator` | Checks URL format. |
| `RegexValidator` | Checks a value against a regular expression. |
| `DecimalValidator` | Checks decimal digit and precision limits. |

### Important point about validators

Validators run during form validation, Django Admin saves, or explicit model validation—they are **not** automatically run when calling `save()`.

```python
question = Question(question_text="")
question.full_clean()
```

If validation fails, Django raises `ValidationError`. Database constraints such as `unique=True` or `CheckConstraint` enforce rules directly at the database level even when `full_clean()` is skipped.

## Python Module vs. Python Class

- **Module:** A `.py` file (e.g., `models.py`) that holds code you reuse with `import`.
- **Class:** A blueprint inside a file (`class Question:`) used to create objects.

```python
# polls/models.py (module)
class Question(models.Model):  # class
    question_text = models.CharField(max_length=200)
```


------------------------------------------------------------------------

# Django ORM

## What is ORM?

ORM stands for Object-Relational Mapping. Django ORM lets work with database records using Python objects and methods instead of writing SQL for every operation.

For example, this SQL:

``` sql
SELECT * FROM polls_question;
```

can be written using Django ORM:

``` python
Question.objects.all()
```

Django translates ORM operations into SQL for the configured database.

## What is a QuerySet?

A QuerySet represents a collection of database records returned by a
Django ORM query.

For example:

``` python
questions = Question.objects.all()
```

Here, `questions` is a QuerySet. It can represent zero, one, or many `Question` records.



## Using ORM queries in Django Shell

we can test ORM queries without creating a view by opening the Django
shell:

``` bash
python manage.py shell
```

Then I import my models:

``` python
from polls.models import Question, Choice
```

### Common ORM operations

**Get all questions**

``` python
Question.objects.all()
```

**Get one question**

``` python
Question.objects.get(id=1)
```

`get()` expects exactly one result. It raises `DoesNotExist` if no record matches and `MultipleObjectsReturned` if more than one record matches.

**Filter questions**

``` python
Question.objects.filter(id=1)
```

`filter()` returns a QuerySet, even if only one record matches.

**Exclude records**

``` python
Question.objects.exclude(id=1)
```

**Create a record**

``` python
Question.objects.create(
    question_text="Which language do you prefer?"
)
```

**Update records**

``` python
Question.objects.filter(id=1).update(
    question_text="Updated question?"
)
```

`update()` performs a direct database update and does not call each model instance's `save()` method.

**Delete records**

``` python
Question.objects.filter(id=1).delete()
```

**Count records**

``` python
Question.objects.count()
```

**Order records**

``` python
Question.objects.order_by("-pub_date")
```

The minus sign means descending order. Without the minus sign, the order is ascending.

**Get choices belonging to a question**

``` python
question = Question.objects.get(id=1)
question.choice_set.all()
```

Django creates the reverse relation `choice_set` by default when a
`ForeignKey` does not define a custom `related_name`.

##  QuerySet lookup examples

Django provides field lookups that let us filter records using conditions.

``` python
Question.objects.filter(id__exact=1)
Question.objects.filter(question_text__contains="Python")
Question.objects.filter(question_text__icontains="python")
Question.objects.filter(id__gt=2)
Question.objects.filter(id__gte=2)
Question.objects.filter(id__lt=10)
Question.objects.filter(id__in=[1, 2, 3])
```
## Turning ORM Queries into SQL in Django Shell

In `python manage.py shell`, you can inspect the SQL behind Django ORM calls either before execution with `str(qs.query)` or after execution with `connection.queries`.

### 1. Before run (`qs.query`)

Lazy `QuerySet` objects expose `.query`, which prints the SQL Django plans to run without hitting the database:

```python
from polls.models import Choice

qs = Choice.objects.filter(votes__gte=3).order_by("-votes")
print(str(qs.query))
```


### 2. After Executed SQL (`connection.queries`)

When `DEBUG = True`, Django logs every SQL statement actually sent to the database (including eager calls and writes):

```python
from django.db import connection, reset_queries
from django.db.models import Sum
from polls.models import Choice

reset_queries()
Choice.objects.aggregate(total_votes=Sum("votes", default=0))

for entry in connection.queries:
    print(entry["time"], entry["sql"])
```

When `DEBUG = False`, `connection.queries` stays empty (`[]`).

## What are aggregations?

Aggregation calculates summary values across a set of database records (such as total choices, total votes, or average, highest, and lowest vote counts) using `Count`, `Sum`, `Avg`, `Max`, and `Min`.

```python
from django.db.models import Count, Sum

Choice.objects.aggregate(total_choices=Count("id"))
# {"total_choices": 10}

Choice.objects.aggregate(total_votes=Sum("votes", default=0))
```

`aggregate()` returns a dictionary containing the calculated summary values.

## What are annotations?

Annotation attaches a calculated value to each object in a `QuerySet`:

```python
from django.db.models import Count

questions = Question.objects.annotate(total_choices=Count("choice"))

for question in questions:
    print(question.question_text, question.total_choices)
```

Each returned `Question` object has an extra `total_choices` attribute.

## Difference between aggregation and annotation

| Aggregation | Annotation |
| :--- | :--- |
| Calculates summary values across the selected records | Adds calculated values to each object in a `QuerySet` |
| Returns a dictionary | Returns a `QuerySet` of annotated objects |
| Example: total number of choices | Example: number of choices for each question |
| Uses `aggregate()` | Uses `annotate()` |

- `aggregate()` answers: "How many choices are there in total?"
- `annotate()` answers: "How many choices does each question have?"

## What is a migration file?

A migration file is a Python file (such as `polls/migrations/0001_initial.py`) that records a change to the database structure or data. Django generates migration files from model changes and applies them to keep the database schema in sync.

### Important migration commands

- **Create migration files** from model changes:
  ```bash
  python manage.py makemigrations
  ```
- **Apply pending migrations** to the database (tracked in `django_migrations`):
  ```bash
  python manage.py migrate
  ```

  ```bash
  python manage.py showmigrations

  ```

### Difference between `makemigrations` and `migrate`

- `makemigrations` creates migration files from model changes.
- `migrate` applies those migration files to the database.

## What are SQL transactions?

A database transaction is a group of database operations treated as one logical unit. For example, transferring money between two accounts requires:

1. Deduct money from Account A.
2. Add the same amount to Account B.

Both operations should succeed together. If one fails, the transaction rolls back so only part of the transfer is never saved.

### ACID properties

| Property | Meaning |
| :--- | :--- |
| Atomicity | All operations succeed, or the transaction is rolled back. |
| Consistency | The database moves from one valid state to another valid state. |
| Isolation | Concurrent transactions are controlled so they do not interfere incorrectly. |
| Durability | Once committed, changes persist according to the database's guarantees. |

## What are atomic transactions in Django?

Django provides `transaction.atomic()` to group database operations into one transaction, preventing partial updates when multiple writes depend on each other:

```python
from django.db import transaction
from django.utils import timezone

with transaction.atomic():
    question = Question.objects.create(
        question_text="Which language do you prefer?",
        pub_date=timezone.now(),
    )
    Choice.objects.create(question=question, choice_text="Python")
    Choice.objects.create(question=question, choice_text="Java")
```

If an exception escapes the block, Django rolls it back. If the block completes without error, Django commits it (subject to any surrounding transaction). It also works as a decorator:

```python
from django.db import transaction
from django.utils import timezone

@transaction.atomic
def create_question():
    question = Question.objects.create(
        question_text="Which language do you prefer?",
        pub_date=timezone.now(),
    )
    Choice.objects.create(question=question, choice_text="Python")
```

## Difference between a SQL transaction and Django `atomic()`

A transaction is a database concept supported through SQL commands such as `BEGIN`, `COMMIT`, and `ROLLBACK`. Django's `transaction.atomic()` is the Python API that manages those transactions around your ORM or database calls.


## References 
- Django official documentation
- w3 schools Django tutorial ```https://www.w3schools.com/django/index.php```
- Youtube tutorials by Teluso ```https://youtube.com/playlist?list=PLsyeobzWxl7r2ukVgTqIQcl-1T0C2mzau&si=h30ufRdPKn-jVE3w```
- chatgpt