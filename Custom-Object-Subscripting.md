## Custom Indexed Subscripting

To add custom-indexed subscripting support to your class, simply declare and implement the following methods:

    - (id)objectAtIndexedSubscript:(NSUInteger)idx;
    - (void)setObject:(id)obj atIndexedSubscript:(NSUInteger)idx;


## Custom Keyed Subscripting

Similarly, custom-keyed subscripting can be added to your class by declaring and implementing these methods:

    - (id)objectForKeyedSubscript:(id <NSCopying>)key;
    - (void)setObject:(id)obj forKeyedSubscript:(id <NSCopying>)key;