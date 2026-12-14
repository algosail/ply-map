# @plylang/map

Persistent ordered map backed by a height-balanced AVL tree, with full prelude instances and O(log n) lookup, insert, delete, and extrema.

### Types

#### `..opaque Map k v ;`

A persistent ordered map backed by a height-balanced AVL tree.

#### `.data Entry k v .key k .value v ;`

A key-value entry returned by toEntries and accepted by fromEntries.

### Instances

- `Show k, Show v => Show ( Entry k v )`
- `Setoid k, Setoid v => Setoid ( Entry k v )`
- `Ord k, Ord v => Ord ( Entry k v )`
- `Ord k => Semigroup ( Map k v )`
- `Ord k => Monoid ( Map k v )`
- `Setoid k, Setoid v => Setoid ( Map k v )`
- `Ord k, Ord v => Ord ( Map k v )`
- `Show k, Show v => Show ( Map k v )`
- `Functor ( Map k )`
- `Foldable ( Map k )`
- `Traversable ( Map k )`
- `Ord k => Filterable ( Map k )`

### Words

#### `.def emptyMap ( -- ( Map k v ) ) ;`

An empty map.

```ply
emptyMap isEmpty  ' => true
```

#### `.def singleton ( k v -- ( Map k v ) ) ;`

A map containing a single key-value pair.

```ply
"a" 10 singleton "a" lookup  ' => 10 Just
```

#### `.def isEmpty ( ( Map k v ) -- Bool ) ;`

True when the map contains no entries.

```ply
"a" 10 singleton isEmpty  ' => false
```

#### `.def lookup ( Ord k => ( Map k v ) k -- ( Maybe v ) ) ;`

Looks up the value for a key.

```ply
"a" 10 singleton "a" lookup  ' => 10 Just
"a" 10 singleton "b" lookup  ' => Nothing
```

#### `.def member ( Ord k => ( Map k v ) k -- Bool ) ;`

True when the key is present in the map.

```ply
"a" 10 singleton "a" member  ' => true
```

#### `.def findMin ( ( Map k v ) -- ( Maybe ( Entry k v ) ) ) ;`

Returns the entry with the smallest key in O(log n) time.

```ply
emptyMap 5 "e" insert 2 "b" insert 8 "h" insert 1 "a" insert 3 "c" insert findMin  ' => 1 "a" Entry Just
```

#### `.def findMax ( ( Map k v ) -- ( Maybe ( Entry k v ) ) ) ;`

Returns the entry with the largest key in O(log n) time.

```ply
emptyMap 5 "e" insert 2 "b" insert 8 "h" insert 1 "a" insert 3 "c" insert findMax  ' => 8 "h" Entry Just
```

#### `.def insert ( Ord k => ( Map k v ) k v -- ( Map k v ) ) ;`

Inserts or replaces a key-value entry, rebalancing the tree.

```ply
emptyMap "x" 1 insert "x" 99 insert "x" lookup  ' => 99 Just
```

#### `.def insertWith ( Ord k => ( Map k v ) k v ( v v -- v ) -- ( Map k v ) ) ;`

Inserts a key-value entry; if the key already exists, calls the quotation with old (lower) and new (upper) values.

```ply
emptyMap "a" 10 insert "a" 3 [ sub ] insertWith "a" lookup  ' => 7 Just
```

#### `.def delete ( Ord k => ( Map k v ) k -- ( Map k v ) ) ;`

Removes a key if present, returning the updated map.

```ply
emptyMap "a" 1 insert "b" 2 insert "c" 3 insert "b" delete keys  ' => < "a" "c" >
```

#### `.def pop ( Ord k => ( Map k v ) k -- ( Map k v ) ( Maybe v ) ) ;`

Removes a key if present, returning both the updated map and the removed value.

```ply
emptyMap "a" 10 insert "b" 20 insert "c" 30 insert "b" pop [ keys ] dip  ' => < "a" "c" > 20 Just
```

#### `.def alter ( Ord k => ( Map k v ) k ( ( Maybe v ) -- ( Maybe v ) ) -- ( Map k v ) ) ;`

Updates, inserts, or removes the entry at a key using a quotation on Maybe.

#### `.def update ( Ord k => ( Map k v ) k ( v -- ( Maybe v ) ) -- ( Map k v ) ) ;`

Updates or deletes the value at an existing key; does nothing if the key is absent.

```ply
emptyMap "a" 10 insert "a" [ 10 add Just ] update "a" lookup  ' => 20 Just
```

#### `.def union ( Ord k => ( Map k v ) ( Map k v ) -- ( Map k v ) ) ;`

Combines two maps; entries in the upper map override entries in the lower map.

```ply
emptyMap "a" 1 insert "b" 2 insert emptyMap "b" 20 insert "c" 3 insert union values  ' => < 1 20 3 >
```

#### `.def unionWith ( Ord k => ( Map k v ) ( Map k v ) ( v v -- v ) -- ( Map k v ) ) ;`

Combines two maps, resolving key collisions with the quotation ( lowerVal upperVal -- merged ).

```ply
emptyMap "a" 1 insert "b" 2 insert emptyMap "b" 20 insert "c" 3 insert [ add ] unionWith values  ' => < 1 22 3 >
```

#### `.def unions ( Ord k, Foldable f => ( f ( Map k v ) ) -- ( Map k v ) ) ;`

Left-biased union of all maps in a Foldable; earlier maps win on duplicate keys.

#### `.def intersection ( Ord k => ( Map k v ) ( Map k w ) -- ( Map k v ) ) ;`

Keeps entries from the lower map whose keys also exist in the upper map.

```ply
emptyMap "a" 1 insert "b" 2 insert emptyMap "b" "two" insert "c" "three" insert intersection toEntries  ' => < "b" 2 Entry >
```

#### `.def intersectionWith ( Ord k => ( Map k a ) ( Map k b ) ( a b -- c ) -- ( Map k c ) ) ;`

Combines values for keys present in both maps using ( lowerVal upperVal -- merged ).

#### `.def difference ( Ord k => ( Map k v ) ( Map k w ) -- ( Map k v ) ) ;`

Keeps entries from the lower map whose keys are not in the upper map.

```ply
emptyMap "a" 1 insert "b" 2 insert emptyMap "b" "x" insert "c" "y" insert difference toEntries  ' => < "a" 1 Entry >
```

#### `.def isSubmap ( Ord k, Setoid v => ( Map k v ) ( Map k v ) -- Bool ) ;`

True when every key-value pair in the lower map exists with an equal value in the upper map.

```ply
emptyMap "a" 1 insert "c" 3 insert emptyMap "a" 1 insert "b" 2 insert "c" 3 insert isSubmap  ' => true
```

#### `.def foldWithKey ( ( Map k v ) b ( b k v -- b ) -- b ) ;`

Folds all entries in ascending key order.

#### `.def mapWithKey ( ( Map k v ) ( k v -- w ) -- ( Map k w ) ) ;`

Maps every value with access to its key, preserving tree structure.

#### `.def filterWithKey ( Ord k => ( Map k v ) ( k v -- Bool ) -- ( Map k v ) ) ;`

Keeps only entries for which the predicate returns true.

#### `.def mapMaybe ( Ord k => ( Map k a ) ( a -- ( Maybe b ) ) -- ( Map k b ) ) ;`

Maps each value to a Maybe and keeps only Just entries.

#### `.def mapMaybeWithKey ( Ord k => ( Map k a ) ( k a -- ( Maybe b ) ) -- ( Map k b ) ) ;`

Maps each key-value pair to a Maybe and keeps only Just entries.

#### `.def traverseWithKey ( Applicative f => ( Map k a ) ( k a -- ( f b ) ) -- ( f ( Map k b ) ) ) ;`

Traverses all entries in ascending key order with access to keys, preserving tree structure.

#### `.def keys ( ( Map k v ) -- ( Array k ) ) ;`

All keys in ascending order.

```ply
emptyMap "b" 2 insert "a" 1 insert keys  ' => < "a" "b" >
```

#### `.def values ( ( Map k v ) -- ( Array v ) ) ;`

All values in ascending key order.

```ply
emptyMap "b" 2 insert "a" 1 insert values  ' => < 1 2 >
```

#### `.def toEntries ( ( Map k v ) -- ( Array ( Entry k v ) ) ) ;`

All entries in ascending key order.

#### `.def fromEntries ( Ord k => ( Array ( Entry k v ) ) -- ( Map k v ) ) ;`

Builds a map from an array of entries; later entries win on duplicate keys.

```ply
< "b" 2 Entry "a" 1 Entry > fromEntries keys  ' => < "a" "b" >
```

#### `.def fromFoldable ( Ord k, Foldable f => ( f ( Entry k v ) ) -- ( Map k v ) ) ;`

Builds a map from any Foldable of entries; later entries win on duplicate keys.

```ply
"k" 42 Entry Just fromFoldable toEntries  ' => < "k" 42 Entry >
```

#### `.def fromFoldableWith ( Ord k, Foldable f => ( f ( Entry k v ) ) ( v v -- v ) -- ( Map k v ) ) ;`

Builds a map from any Foldable of entries, combining duplicate keys with ( old new -- merged ).

```ply
< "a" 10 Entry "b" 5 Entry "a" 3 Entry > [ sub ] fromFoldableWith toEntries  ' => < "a" 7 Entry "b" 5 Entry >
```

