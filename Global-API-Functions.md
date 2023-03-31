## `cxxs::stream`
```cpp
template<typename T, template<typename, typename...> typename C>
requires(std::is_copy_assignable_v<T> && concepts::is_const_iterable<C<T>>)
cxxs::stream(const C<T>& container) noexcept -> BasicStream<IteratorStreamable<typename C<T>::const_iterator>>
```
#### Type Parameters
| Name  | Description                                            |
|-------|--------------------------------------------------------|
| T     | The element type of the stream to be created.          |
| C     | The container template type to create the stream from. |
#### Parameters
| Name      | Description                                             |
|-----------|---------------------------------------------------------|
| container | A reference to the container to create the stream from. |

## `cxxs::owning`
```cpp
template<typename T, template<typename, typename...> typename C>
requires(std::is_copy_assignable_v<T> && concepts::is_const_iterable<C<T>>)
cxxs::owning(C<T> container) noexcept -> BasicStream<OwningIteratorStreamable<typename C<T>::const_iterator>>
```
#### Type Parameters
| Name  | Description                                            |
|-------|--------------------------------------------------------|
| T     | The element type of the stream to be created.          |
| C     | The container template type to create the stream from. |
#### Parameters
| Name      | Description                              |
|-----------|------------------------------------------|
| container | The container to create the stream from. |

## `cxxs::reverse`
```cpp
template<typename T, template<typename, typename...> typename C>
requires(std::is_copy_assignable_v<T> && concepts::is_const_iterable<C<T>>)
cxxs::stream(const C<T>& container) noexcept -> BasicStream<IteratorStreamable<typename C<T>::const_iterator>>
```
#### Type Parameters
| Name  | Description                                            |
|-------|--------------------------------------------------------|
| T     | The element type of the stream to be created.          |
| C     | The container template type to create the stream from. |
#### Parameters
| Name      | Description                                             |
|-----------|---------------------------------------------------------|
| container | A reference to the container to create the stream from. |

## `cxxs::singlet`
```cpp
template<typename T>
requires(std::is_copy_assignable_v<T>)
cxxs::singlet(T element) noexcept -> BasicStream<SingletStreamable<T>>
```
#### Type Parameters
| Name       | Description                                            |
|------------|--------------------------------------------------------|
| T          | The element type of the stream to be created.          |

## `cxxs::counting`
```cpp
template<typename T>
requires(std::is_copy_assignable_v<T>)
cxxs::counting(T element, size_t max_count) noexcept -> BasicStream<CountingStreamable<T>>
```
#### Type Parameters
| Name       | Description                                            |
|------------|--------------------------------------------------------|
| T          | The element type of the stream to be created.          |