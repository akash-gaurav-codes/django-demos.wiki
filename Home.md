# django-demos


Imagine a _hypothetical scenario_ where a university has an app for prospective PG students. The idea is that those seeking admissions should first gather as much information about the university, its courses, faculty, culture, anything and everything and take notes. While this exercise helps them to make better choices regarding the courses, etc. it would also showcase their exploratory and note taking skills which the university takes into consideration.

This project has **two django apps accordingly - form and outliner.** A third app serves as the landing page with links to the other two. Later, it will grow as new apps get added to this project.

Its a _demo_ project **focusing mainly on backend** using **Django 1.10**

The **outliner** app uses django-REST-framework to implement CRUD. It can return responses in JSON format as well as in rendered HTML. Each entry that the user creates can have multiple child entries and each child can have its own childen and so on upto any level. I implemented this using self-referencing foreign key.

Please add this to your projects _settings.py_ to run _outliner_
```python
REST_FRAMEWORK = {
    'DEFAULT_RENDERER_CLASSES': (
        'rest_framework.renderers.TemplateHTMLRenderer',
        'rest_framework.renderers.BrowsableAPIRenderer',
    )
}
```

The second app, **admitForm**, implements a POST request handling _without  django-REST-framework_. It uses javascript for form input validation.

The frontend has been built with Bootstrap framework.

Below are some screenshots:
[[https://github.com/akash-gaurav-codes/django-demos/blob/master/demo_pg_admission/screenshots/welcome.png|alt=simple Welcome page]]
***

[[https://github.com/akash-gaurav-codes/django-demos/blob/master/demo_pg_admission/screenshots/o1.png|alt=Outliner first page]]
***

[[https://github.com/akash-gaurav-codes/django-demos/blob/master/demo_pg_admission/screenshots/o2.png|alt=Outliner entry]]
***

[[https://github.com/akash-gaurav-codes/django-demos/blob/master/demo_pg_admission/screenshots/a1.png|alt=admitForm]]

***

Checkout my [Trello Board](https://trello.com/b/SBcRePcY/django-demo-pg-admissions) with _Definitions of Done_ for each task and its priority (_Must-Have or Should-Have or Could-Have_)
