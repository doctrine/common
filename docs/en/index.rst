Overview
========

Doctrine Common is a library that provides extensions to core PHP
functionality. It is mostly used internally by other Doctrine projects,
such as the ORM, rather than directly by applications.

The package has become smaller over time: components that used to live
here, such as collections, annotations, caching and reflection, were
extracted into their own packages. What remains is:

- **Proxy generation** (``Doctrine\Common\Proxy``) — generating proxy
  classes that lazily initialize the objects they stand in for. The ORM
  uses this to implement lazy loading of entities. These classes are
  deprecated since 3.5.
- **Class loading** (``Doctrine\Common\ClassLoader``) — a convention-based
  class loader mapping namespaces to directories, documented in
  :doc:`reference/class-loading`. It is deprecated and will be removed in
  version 4.0; use Composer's autoloader instead.
- **Utilities** (``Doctrine\Common\Util``) — ``ClassUtils`` for working
  with class names, including resolving the real class behind a proxy,
  and the deprecated ``Debug`` helper.
- **Comparable** (``Doctrine\Common\Comparable``) — an interface for
  objects that can compare themselves to other objects.

For most of these, prefer the dedicated replacement packages in new code;
this documentation mainly exists for the class loader described below.

.. toctree::
   :depth: 2
   :glob:

   *
