Duplicating http://en.cppreference.com/w/cpp/container/vector

----

<small>Defined in header `<vector>`</small>

<small id="a1">[(1)](#f1)</small>
```cpp
template<
    class T,
    class Allocator = std::allocator<T>    
> class vector;
```
<small id="a2">[(2)](#f2)</small>
```cpp
namespace pmr {
    template <class T>
    using vector = std::vector<T, std::pmr::polymorphic_allocator<T>>;
}
```

1. <small id="f1">`std::vector` is a sequence container that encapsulates dynamic size arrays.</small> [↩](#a1)
2. <small id="f2">`std::pmr::vector` is an alias template that uses a polymorphic allocator</small> [↩](#a2)

... (extra information, easy to format text) ...

## Template parameters

* `T`. The type of the elements.
    <table>
      <tbody>
        <tr>
          <td>
            <code>T</code> must meet the requirements of <code>CopyAssignable</code> and 
            <code>CopyConstructible</code>.
          </td>
          <td>(until&nbsp;C++11)</td>
        </tr>
        <tr>
          <td>
            The requirements that are imposed on the elements depend on the actual operations
            performed on the container. Generally, it is required that element type is a complete
            type and meets the requirements of <code>Erasable</code>, but many member functions impose
            stricter requirements. 
          </td>
          <td>(since&nbsp;C++11)<br>(until&nbsp;C++17)</td>
        </tr>
        <tr>
          <td>
            The requirements that are imposed on the elements depend on the actual operations
            performed on the container. Generally, it is required that element type meets the
            requirements of <code>Erasable</code>, but many member functions impose stricter
            requirements. This container (but not its members) can be instantiated with an
            incomplete element type if the allocator satisfies the allocator completeness requirements. 
          </td>
          <td>(since&nbsp;C++17)</td>
        </tr>
      </tbody>
    </table>
* `Allocator`. An allocator that is used to acquire/release memory and to construct/destroy the elements in that memory. The type must meet the requirements of Allocator. The behavior is undefined if `Allocator::value_type` is not the same as `T`.

## Specializations

The standard library provides a specialization of std::vector for the type bool, which may be optimized for space efficiency. 

<table>
  <tr>
    <td><code>vector&lt;bool&gt;</code></td>
    <td>space-efficient dynamic bitset</td>
  </tr>
</table>

... (other sections) ...

## Member functions

<table>
  <tr>
    <td>(constructor)</td>
    <td>
      <details>
        <summary>constructs the <code>vector</code></summary>
        <table>
          <tr>
            <td><code>explicit vector( const Allocator& alloc = Allocator() );</code></td>
            <td>(until&nbsp;C++14)</td>
          </tr>
          <tr>
            <td>
              <code>vector() : vector( Allocator() ) {}</code><br>
              <code>explicit vector( const Allocator& alloc );</code>
            </td>
            <td>(since&nbsp;C++14)<br>(until&nbsp;C++17)</td>
          </tr>
          <tr>
            <td>
              <code>vector() noexcept(noexcept(Allocator())): vector( Allocator() ) {}</code><br>
              <code>explicit vector( const Allocator& alloc ) noexcept;</code>
            </td>
            <td>(since&nbsp;C++17)</td>
          </tr>
          <tr><td>...</td></tr>
        </table>
      </details>
    </td>
  </tr>
</table>