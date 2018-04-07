Property maps are inspired by the [Boost Property Map Library](https://www.boost.org/doc/libs/1_66_0/libs/property_map/doc/property_map.html). However, they are designed not only as lightweight temporary objects for graph algorithms but also as container storage for automaton transition functions, offering traversal interface when possible. One drawback is that they can't be passed by value, only by universal reference.

Design rationale:

- Having just `operator[]` and its const version in some sense look nicer than `get` and `put` functions. Random access iterator, that can be passed as property map, natively supports such interface. However, for non-const objects non-const `operator[]` is always called. This is a problem for `associative_property_map`, because empty elements will be inserted into it even when we just want to access the map, not modify it. This problem can be avoided by writing `static_cast<const associative_property_map&>(map)[key]` for every access, but `get` and `put` functions seem more convenient.

- `put` and `invert` functions take arguments by value while `const&` may be more appropriate to guarantee that arguments won't be unnecessarily copied. However, values that are non-const references must be supported, and compilers are expected to avoid copying when the template arguments are known anyway.

- `clear` method would be nice to have, but not all property maps support it, and I don't think it deserves separate `convertible` flag. Introducing well-thought property map categories may simplify its implementation.