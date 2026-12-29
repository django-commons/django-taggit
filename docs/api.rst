The API
=======

After you've got your ``TaggableManager`` added to your model you can start
playing around with the API.

.. class:: TaggableManager([verbose_name="Tags", help_text="A comma-separated list of tags.", through=None, blank=False])

    :param verbose_name: The verbose_name for this field.
    :param help_text: The help_text to be used in forms (including the admin).
    :param through: The through model, see :doc:`custom_tagging` for more
        information.
    :param blank: Controls whether this field is required.

    .. method:: add(*tags, through_defaults=None, tag_kwargs=None)

        This adds tags to an object. The tags can be either ``Tag`` instances, or
        strings::

            >>> apple.tags.all()
            []
            >>> apple.tags.add("red", "green", "fruit")

        Use the ``through_defaults`` argument to specify values for your custom
        ``through`` model, if needed.

        The ``tag_kwargs`` argument allows one to specify parameters for the tags
        themselves.

    .. method:: remove(*tags)

        Removes a tag from an object. No exception is raised if the object
        doesn't have that tag.

    .. method:: clear()

        Removes all tags from an object.

    .. method:: set(tags, *, through_defaults=None, clear=False)

        If ``clear = True`` removes all the current tags and then adds the
        specified tags to the object. Otherwise sets the object's tags to those
        specified, removing only the missing tags and adding only the new tags.

        Use the ``through_defaults`` argument to specify values for your custom
        ``through`` model, if needed.

    .. method: most_common()

        Returns a ``QuerySet`` of all tags, annotated with the number of times
        they appear, available as the ``num_times`` attribute on each tag. The
        ``QuerySet``is ordered by ``num_times``, descending.  The ``QuerySet``
        is lazily evaluated, and can be sliced efficiently.

        :param min_count: Specify a min count to limit the returned queryset

    .. method:: similar_objects()

        Returns a list (not a lazy ``QuerySet``) of other objects tagged
        similarly to this one, ordered with most similar first. Each object in
        the list is decorated with a ``similar_tags`` attribute, the number of
        tags it shares with this object.

        If the model is using generic tagging (the default), this method
        searches tagged objects from all classes. If you are querying on a
        model with its own tagging through table, only other instances of the
        same model will be returned.

    .. method:: similar_objects_for(sources)

        Returns a lazy ``QuerySet`` of matches from the same model. Pass a
        single instance to filter or limit the results in the database.
        For example, to find up to five published articles that share at
        least two tags with this article::

            >>> related = Article.tags.similar_objects_for(article)
            >>> related.filter(published=True, similar_tags__gte=2)[:5]

        Pass a queryset of source objects to get matches for a whole batch.
        Each result has a ``similar_to_id`` attribute with the source's primary
        key and a ``similar_tags`` attribute with the number of shared tags.
        A match can appear once for each source it shares tags with. Each
        source is excluded from its own results.

        Results are ordered by source ID, then by most shared tags, with
        ties broken by primary key. For a page of articles, reuse the primary
        keys of the articles on display. This fetches recommendations in one
        more query without selecting the page again::

            >>> from collections import defaultdict
            >>> page = list(Article.objects.order_by("-published_at", "pk")[:20])
            >>> sources = Article.objects.filter(pk__in=[article.pk for article in page])
            >>> recommendations = defaultdict(list)
            >>> for match in Article.tags.similar_objects_for(sources):
            ...     recommendations[match.similar_to_id].append(match)

        If you pass a sliced queryset directly, MySQL and MariaDB require
        a separate query to fetch the source IDs when you call
        ``similar_objects_for()``. The matches are still loaded lazily.

    .. method:: names()

        Convenience method, returning a ``ValuesListQuerySet`` (basically
        just an iterable) containing the name of each tag as a string::

            >>> apple.tags.names()
            ["green and juicy", "red"]

    .. method:: slugs()

        Convenience method, returning a ``ValuesListQuerySet`` (basically
        just an iterable) containing the slug of each tag as a string::

            >>> apple.tags.slugs()
            ["green-and-juicy", "red"]

    .. hint::

       You can subclass ``_TaggableManager`` (note the underscore) to add
       methods or functionality. ``TaggableManager`` takes an optional
       manager keyword argument for your custom class, like this::

          class Food(models.Model):
              # ... fields here
              tags = TaggableManager(manager=_CustomTaggableManager)

Filtering
~~~~~~~~~

To find all of a model with a specific tags you can filter, using the normal
Django ORM API.  For example if you had a ``Food`` model, whose
``TaggableManager`` was named ``tags``, you could find all the delicious fruit
like so::

    >>> Food.objects.filter(tags__name__in=["delicious"])
    [<Food: apple>, <Food: pear>, <Food: plum>]


If you're filtering on multiple tags, it's very common to get duplicate
results, because of the way relational databases work.  Often you'll want to
make use of the ``distinct()`` method on ``QuerySets``::

    >>> Food.objects.filter(tags__name__in=["delicious", "red"])
    [<Food: apple>, <Food: apple>]
    >>> Food.objects.filter(tags__name__in=["delicious", "red"]).distinct()
    [<Food: apple>]

You can also filter by the slug on tags.  If you're using a custom ``Tag``
model you can use this API to filter on any fields it has.
