#Programmes Plant documentation

The Programmes Plant is part of the [XCRI-CAP project](http://www.kent.ac.uk/is/projects/xcri/) at the University of Kent, and is a replacement for the existing Programmes Factory.

### Documentation

The Programmes Plant is written in the [Laravel](http://laravel.com) PHP framework and using [Twitter Bootstrap](http://twitter.github.com/bootstrap/) to implement its user interface. Laravel provides the [Routing](https://github.com/unikent/programmes-plant/blob/develop/application/routes.php), [Controller](https://github.com/unikent/programmes-plant/tree/develop/application/controllers), [Model](https://github.com/unikent/programmes-plant/tree/develop/application/models), and [View](https://github.com/unikent/programmes-plant/tree/develop/application/views) infrastructure for the application. Models in particular make use of the Laravel [Eloquent ORM] (http://laravel.com/docs/database/eloquent) which provides an expressive way of working with a databases, in this case, a MySQL database.

The links below will provide further breakdowns of certain aspects of the architecture of the Programmes Plant.

 * [Caching systems](https://github.com/unikent/programmes-plant/wiki/Caching) - The system of internal caches used within the programmes plant.
 * [SimpleData Model](wiki/SimpleData-Model) - A generic base model used to provide a default set of functionality.
 * [Revisionable Model](Revisionable) - How are internal revisioning system functions.
 * [Mutatable Model](Mutatable) - How we allow data models to be altered and extended from within the system.