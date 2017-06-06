Welcome to the sentinelsat project. Here's how we work.

Code of Conduct
===============

First of all: the sentinelsat project has a code of conduct. Please read
the CODE\_OF\_CONDUCT file, it's important to all of us.

Rights
======

The GNU Affero General Public License v3.0 (see LICENSE) applies to all contributions.

Issue Conventions
=================

Please search existing issues, open and closed, before creating a new
one.

Please provide these details as well as tracebacks and relevant logs. 

Short, Self Contained, Correct (Compilable), Examples ([SSCCEs](http://sscce.org/)) 
demonstrating the issue are especially helpful!

Design Principles
=================

1. sentinelsat is meant to be not more and not less than a Pythonic 
client to [Copernicus Open Access Hub](https://scihub.copernicus.eu/dhus) and other 
manifestations of  the [Data Hub System (DHuS)](http://sentineldatahub.github.io/DataHubSystem).
2. sentinelsat should interface the functions of DHuS where possible, rather than 
replicating them in Python.
3. ...

Git Conventions
===============

We use a variant of centralized workflow described in the [Git
Book](https://git-scm.com/book/en/v2/Distributed-Git-Distributed-Workflows).

...

Work on features in a new branch of the mapbox/sentinelsat repo or in a
branch on a fork. Create a [GitHub pull
request](https://help.github.com/articles/using-pull-requests/) when the
changes are ready for review. We recommend creating a pull request as
early as possible to give other developers a heads up and to provide an
opportunity for valuable early feedback.

Code Conventions
================

sentinelsat supports Python 2 and Python 3 in the same code base.

We strongly prefer code adhering to
[PEP8](https://www.python.org/dev/peps/pep-0008/).

Tests are mandatory for new features. We use
[pytest](https://pytest.org).

We aspire to 100% coverage.

Development Environment
=======================

Developing sentinelsat requires Python 2.7 or any final release after and
including 3.4. We prefer developing with the most recent version of
Python but recognize this is not possible for all contributors.

Initial Setup
-------------

First, clone sentinelsat's `git` repo:

```
$ git clone https://github.com/sentinelsat/sentinelsat
```

Development should occur within a [virtual
environment](http://docs.python-guide.org/en/latest/dev/virtualenvs/) to
better isolate development work from custom environments.

In some cases installing a library with an accompanying executable
inside a virtual environment causes the shell to initially look outside
the environment for the executable. If this occurs try deactivating and
reactivating the environment.


Installing sentinelsat
----------------------

sentinelsat and its dependencies can be installed with `$ pip`. Installing sentinelsat in
editable mode while developing is very convenient but only affects the
Python files. Specifying the `[test]` extra in the command below tells
`$ pip` to also install sentinelsat's dev dependencies.

```
$ pip install -e .[test]
```

The dependencies required to build the docs can be installed with:

```
$ pip install -e .[docs]
```

Running the tests
-----------------

sentinelsat's tests live in `tests` and generally match the main
package layout.

To run the entire suite and the code coverage report:

```
$ py.test --cov sentinelsat --cov-report term-missing
```