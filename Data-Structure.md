What kind of data do we need to store and move around?

# Person

_When people do things on the site, we'll want to know who they are._

* **uuid** - depending on what identity looks like, we may need a separate UUID for simpler querying.
* **created** - timestamp for when this person record was created. Not entirely sure we need this, but seems worth recording just in case.
* **identity** - something like username, but without words. To connect with someone, I need some way to identify them. Maybe something with colors and shapes, like flags?
* **key** - some way to authenticate. Could maybe be a password, since it won't be shown anywhere, but might be better to maintain the "no words" thing even here. Maybe music?

# Post

_The thing people are sharing._

* **uuid** - a way to address a given post.
* **created** - timestamp for when this post was created, presuming people will want some way to see newer things.
* **person_id** - the person who made this.
* **notes** - a list of notes, of different frequency (or rest, or percussion sound?) and length. Don't see any need to store/move notes individually, so probably a JSON blob.
* **instrument** - an indicator of what the notes should sound like. Maybe only one instrument to start?

# Watch

_One person wants to pay attention to another._

* **uuid** - a way to address a given watch.
* **created** - timestamp for when this watch began. Not entirely sure we need this, but seems worth recording just in case.
* **watcher_id** - the person doing the watching.
* **watchee_id** - the person being watched.
