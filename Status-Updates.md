Semi-regular status updates on libasdf development progress

# 2025-06-17

With the merging of [PR #20](https://github.com/asdf-format/libasdf/pull/20) I think the most important work on "low-level" parsing of ASDF files is in good shape.  There is more work to be done on specific use cases, especially streaming I/O but that is a somewhat niche case, not of highest priority.  Remaining to do there is:

* Support reading and taking advantage of the ASDF block index
* Capture ranges of padding / empty space in files -- this will be important to make note of for writing updates to an existing file

I would like to get the block index working.  Capturing the padding ranges should be mostly straightforward as well, but I will defer that until thinking more about writing.

The next step is to start adding APIs for actually reading values out of the tree.  At first pass this is just a thin wrapper around libfyaml, but with a few enhancements:

* Extended support for different types of scalar values: libfyaml, like some other low-level YAML parsers, punt on how to interpret scalar values into some native type.  This makes sense: if I have a key like `count: 8` I could read that as virtually any integer type in C.  Python will interpret it as an `int`, though I could also technically read it as a string (`char *`) if I wanted to as well.

My idea is to have an `asdf_value_t` type that would be a tagged union of different types.  If it is a scalar value, by default it remains "uninterpreted", and there is a function to receive its raw, uninterpreted value.  But libasdf will have a preferred default interpretation of value that follows predictable logic similar to Python, and functions for accessing the value as a given type if possible (or return an error result if not).  the `asdf_value_t` is then (lazily) re-cast to a more specific value type.

This logic applies (as a first pass) for standard built-in scalar types, but will also eventually be used for custom tagged types (which can include mappings and arrays, as well as scalars).  I will document my prototype concept for extension types in the next status update.