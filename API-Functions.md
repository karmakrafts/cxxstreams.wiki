# Global Functions

### `cxxs::stream`
(**const C&lt;T&gt;& container**) noexcept -&gt; **BasicStream&lt;IteratorStreamable&lt;typename C&lt;T&gt;::const_iterator&gt;**
#### Type Parameters
| Name           | Description                                            |
|----------------|--------------------------------------------------------|
| **T**          | The element type of the stream to be created.          |
| **C**&lt;T&gt; | The container template type to create the stream from. |

### `cxxs::owning`
#### Type Parameters
| Name           | Description                                            |
|----------------|--------------------------------------------------------|
| **T**          | The element type of the stream to be created.          |
| **C**&lt;T&gt; | The container template type to create the stream from. |

### `cxxs::reverse`
#### Type Parameters
| Name           | Description                                            |
|----------------|--------------------------------------------------------|
| **T**          | The element type of the stream to be created.          |
| **C**&lt;T&gt; | The container template type to create the stream from. |

### `cxxs::singlet`
#### Type Parameters
| Name           | Description                                            |
|----------------|--------------------------------------------------------|
| **T**          | The element type of the stream to be created.          |

### `cxxs::counting`
#### Type Parameters
| Name           | Description                                            |
|----------------|--------------------------------------------------------|
| **T**          | The element type of the stream to be created.          |

# Member Functions
### `Stream::skip`
### `Stream::filter`
#### Type Parameters
| Name  | Description                         |
|-------|-------------------------------------|
| **P** | The type of the predicate function. |
### `Stream::filter_not_null`

### `Stream::map`
#### Type Parameters
| Name  | Description                                                          |
|-------|----------------------------------------------------------------------|
| **R** | The new element type of the returned stream and its mapper function. |
| **M** | The type of the mapper function to be applied to every element.      |

### `Stream::zip`
### `Stream::reduce`
### `Stream::sum`
### `Stream::collect`
### `Stream::collect_sequence`
### `Stream::collect_to_memory`
### `Stream::for_each`
### `Stream::for_each_indexed`
### `Stream::peek`

### `Stream::all_match`
#### Type Parameters
| Name  | Description                         |
|-------|-------------------------------------|
| **P** | The type of the predicate function. |

### `Stream::any_match`
#### Type Parameters
| Name  | Description                         |
|-------|-------------------------------------|
| **P** | The type of the predicate function. |

### `Stream::none_match`
#### Type Parameters
| Name  | Description                         |
|-------|-------------------------------------|
| **P** | The type of the predicate function. |

### `Stream::deref_all`
### `Stream::deref_not_null`
### `Stream::limit`

### `Stream::distinct`
#### Type Parameters
| Name  | Description                         |
|-------|-------------------------------------|
| **P** | The type of the predicate function. |

### `Stream::flat_map`
### `Stream::flat_zip`
### `Stream::chain`
### `Stream::pre_chain`

### `Stream::drop_while`
#### Type Parameters
| Name  | Description                         |
|-------|-------------------------------------|
| **P** | The type of the predicate function. |

### `Stream::take_while`
#### Type Parameters
| Name  | Description                         |
|-------|-------------------------------------|
| **P** | The type of the predicate function. |