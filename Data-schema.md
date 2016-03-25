Here's the preliminary idea of the data schema:

![Data model](http://yuml.me/8030746a)
_Done by [yuml.me](http://yuml.me/)_



Obviously, in relational databases there is no inheritance, and Rails by default doesn't have a simple way to implement multi table inheritance, but there are gems that make it possible.

Single table inheritance might be implemented too, but I think it would be better fit for various kinds of restaurants for example.