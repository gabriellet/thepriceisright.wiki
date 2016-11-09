Sometimes weird things happen in development. So far we've run into a lot. Here are issues we had and how we eventually fixed them. (These made for great "duh!" moments.)

* Problem: Database attributes not updated after changes made in Python code.
    * Solution: Either make sure to use `save()` or `update()`.
* Problem: Variables weirdly not evaluated when rendering views.
    * Solution: Try putting them in double brackets `{{ like this }}`.
* Problem: Urls not correctly formed.
    * Solution: Check brackets like `{% these %}`
* Problem: Dividing magically returns zero. Always. 
    * Solution: PYTHON INTEGER DIVISION IS STUPID. Try using a float. Cry at lack of typing.
* Problem: CSS files/other static files not found, despite being in `my_app/static/` directory.
    * Solution: Django name spacing is weird. To have this directory structure work you have to put these files in `my_app/static/my_app/` instead. Just put static files in global `/static/` directory. 
* Problem: "Reverse_match() found zero patterns" error at runtime.
    * Solution: URLs need to be named in the main `urls.py`
* Problem: Django can't use return from `aggregate()` in calculation?
    * Solution: Aggregates return dictionaries not values.
* Problem: BRANCH NOT SHOWING AUGH
    * Solution: `git push origin <branch_name>` (See [here](https://git-scm.com/book/ch3-5.html) for details.)