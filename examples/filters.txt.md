# Filters

The general form of a splunk query:

```text
data source | f1 | f2 | f3
```

examples of filters:
where
dedup
stats
....

we chan change the order of filters:

```text
data source | f1 | f2 | f3
data source | f2 | f1 | f3
...
```

In we have N filters we can reorder the filters in N! ways.

The question is in what order do we want the filters?

The answer:
data source | strongest filter | second strongest filter | ...

Why?
TBD

It is obvious that the second of these is better

```text
data source | filter only women | filter only certain cases of cancer
data source | filter only certain of cancer | filter women
```
