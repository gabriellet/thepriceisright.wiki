Sometimes weird things happen in development. So far we've run into a lot. Here are issues we had and how we eventually fixed them. (These made for great "duh!" moments.)

* Problem: Database attributes not updated after changes made in Python code.
    * Solution: Either make sure to use `save()` or `update()`.