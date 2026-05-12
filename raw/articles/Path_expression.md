---
title: Path expression
source: https://en.wikipedia.org/wiki/Path_expression
author:
  - Wikipedia
published: 2006-02-06
created: 2026-05-10
description:
tags:
  - clippings
---
# Path expression
In [query languages](https://en.wikipedia.org/wiki/Query_language "Query language"), **path expressions** identify an object by describing how to navigate to it in some [graph](https://en.wikipedia.org/wiki/Graph_\(data_structure\) "Graph (data structure)") (possibly [implicit](https://en.wikipedia.org/wiki/Implicit_graph "Implicit graph")) of objects. For example, the path expression `*p*.Manager.Home.City` might refer the city of residence of someone's manager. Path expressions have been extended to support [regular expression](https://en.wikipedia.org/wiki/Regular_expression "Regular expression") -like flexibility. [XPath](https://en.wikipedia.org/wiki/XPath "XPath") is an example of a path expression language.

In [concurrency control](https://en.wikipedia.org/wiki/Concurrency_control "Concurrency control"), **path expressions** are a mechanism for expressing permitted sequences of execution. For example, a path expression like " ` {read},  write` " might specify that either multiple simultaneous executions of `read` or a single execution of `write` but not both are allowed at any point in time.

It is important to know that the **path expressions** are a mechanism for the synchronization of processes at the monitor level in the software. That provides a clear and structured approach to the description of shared data and the coordination and communication between concurrent processes. This method is flexible in its ability to express timing, and can be used in different ways.

In addition, **path expressions** are useful for process synchronization for two reasons: first, the close relationship between stream expressions and regular expressions that simplify the task of writing and reasoning about programs that use this synchronization mechanism. Second, synchronization in many concurrent programs in a finite state, and therefore can be adequately described by regular expressions. For precisely the same reasons, path expressions are useful for controlling the behavior of complicated asynchronous circuits. In fact, the finite state assumption may be even more reasonable at the hardware level than at the monitor level.