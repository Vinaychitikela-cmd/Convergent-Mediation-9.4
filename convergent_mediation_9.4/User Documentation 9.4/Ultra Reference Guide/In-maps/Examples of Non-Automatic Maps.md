Non-automatic maps provide explicit mapping between the external and internal formats. Such mappings work on fields with primitive types and/or fields that are instances of other formats. In the latter case, the maps can be nested indefinitely. The following two examples demonstrate these concepts.

**Example - Non-Automatic Maps, all primitives**

 In the following example, a decoder, based on the `in_map`, does the following:

1.  Reads an instance of the external record `ExtFormat`.
    
2.  Associates `ef1` with `if1.` That is, any reference to `if1` forces decoding of the information of `ef1` and, in the process, converts it to an integer.
    
3.  Associates `ef2` with `if2.` That is, any reference to `if2` forces decoding of the information of `ef2` and, in the process, converts it to a string.
    

**Example - Non-Automatic Maps, externals in externals**

In the following example, a decoder, based on the `in_map`, does the following:

1.  Reads an instance of the external record `ExtFormat2`.
    
2.  Associates `ef1` with `if1.` That is, any reference to `if1` forces decoding of the information of `ef1`. The conversion between `ExtFormat1` and `IntFormat1` is, in this case, dictated by the in-map named `InMapFormat1` as declared in `InMapFormat2.`
    

As seen in the example, explicit map specifications for complex formats can become very large, even describing all the internals to map data too, can be a huge task. This is why automatic mapping is normally used.