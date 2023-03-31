## `cxxs::stream`
```cpp
cxxs::stream(const C<T>& container) noexcept -> BasicStream<IteratorStreamable<typename C<T>::const_iterator>>
```
#### Type Parameters
| Name           | Description                                            |
|----------------|--------------------------------------------------------|
| **T**          | The element type of the stream to be created.          |
| **C**&lt;T&gt; | The container template type to create the stream from. |

## `cxxs::owning`
```cpp
cxxs::owning(C<T> container) noexcept -> BasicStream<OwningIteratorStreamable<typename C<T>::const_iterator>>
```
#### Type Parameters
| Name           | Description                                            |
|----------------|--------------------------------------------------------|
| **T**          | The element type of the stream to be created.          |
| **C**&lt;T&gt; | The container template type to create the stream from. |

## `cxxs::reverse`
```cpp
cxxs::stream(const C<T>& container) noexcept -> BasicStream<IteratorStreamable<typename C<T>::const_iterator>>
```
#### Type Parameters
| Name           | Description                                            |
|----------------|--------------------------------------------------------|
| **T**          | The element type of the stream to be created.          |
| **C**&lt;T&gt; | The container template type to create the stream from. |

## `cxxs::singlet`
```cpp
cxxs::singlet(T element) noexcept -> BasicStream<SingletStreamable<T>>
```
#### Type Parameters
| Name           | Description                                            |
|----------------|--------------------------------------------------------|
| **T**          | The element type of the stream to be created.          |

## `cxxs::counting`
```cpp
cxxs::counting(T element, size_t max_count) noexcept -> BasicStream<CountingStreamable<T>>
```
#### Type Parameters
| Name           | Description                                            |
|----------------|--------------------------------------------------------|
| **T**          | The element type of the stream to be created.          |