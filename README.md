# Jupyter + SQLAlchemy Tutorial

An interactive, notebook-based introduction to SQLAlchemy using modern 2.0-style patterns. Work through concise cells that demonstrate both Core and ORM concepts.

## What you’ll learn

- Overview: What SQLAlchemy is (Core vs ORM and the unified 2.0 API).
- Connecting: Create an in-memory SQLite engine and control SQL echo for learning.
- Modeling: Declare ORM-mapped classes with type hints and create tables from metadata.
- Sessions & Transactions: Add, flush, commit, and understand identity mapping.
- Rollbacks: Revert uncommitted changes and see state reset behavior.
- Querying: Use select(), scalars(), filtering (==, !=, like, in_, and/or), ordering, and column selection.
- Relationships: Define one-to-many relationships, navigate both sides, and see cascading writes.
- Working with Existing Databases: Reflect table metadata and query reflected tables.
- Raw SQL: Execute text() queries when you need direct SQL.

## Getting started

1. Open the notebook in Jupyter.
2. Run cells top-to-bottom; each section builds on the previous.
3. Optionally enable echo=True on the engine to see generated SQL.

## Launch the tutorial

Open the notebook:
- [Jupyter-SQLAlchemy.ipynb](https://github.com/LeeBergstrand/Jupyter-SQLAlchemy-Tutorial/blob/master/Jupyter-SQLAlchemy.ipynb)