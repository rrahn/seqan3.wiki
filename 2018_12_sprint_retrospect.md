# December Sprint 2018

## Planned Tasks

 1. Finish refactorisation of the algorithm configuration ✅
 1. Implement affine alignment kernel score only. 🚧 

### 1. New configuration system

 * old interface required a lot of boilerplate meta-functions to convert types to enums and vice versa.

 * Changes for the new configuration class:
   * extended get-interface using template types instead of enum-values.
   * exists static member function to check if a type or a template type exists within the configuration.
   * value_or static member function that returns the configuration element matching the given type or template type or the passed alternative.
   * Pipe interface reduced on `seqan3::pipeable_config_element`
   

#### Code Example for configuration
```cpp

namespace seqan3::detail
{
enum struct my_algo_id : int
{
    config_a,
    config_b
};
}

namespace seqan3
{
struct config_a : public pipeable_config_element<config_a, float>
{
    static constexpr my_algo_id id{my_algo_id::config_a};
};

template <typename t>
struct config_b : public pipeable_config_element<config_b<t>, t>
{
    static constexpr my_algo_id id{my_algo_id::config_b};
};
}

int main()
{
    configuration cfg = config_a{0.2} | config_b{4};
    
    if constexpr (decltype(cfg)::exists<config_b>())
    {
        auto opt = get<config_b>(cfg).value;
        // run algorithm with option from config_b.
    }
    else
    {
        auto opt = cfg.value_or<config_a>(1.0);
        // run algorithm with option from config_a, which defaults to 1.0 if not set.
    }
}
```

Fixed the is_type_specialisation_of unary trait to work with constrainted types 

### 2. Implement affine kernel

 * The alignment algorithm is now a function object instead of free functions
 * Encapsulation of different policies that determine the run-time behaviour instead of tag-dispatching
 * Integrated into execution model for alignments -> at the moment we have a two_way executor integrated into an alignment range that allows streaming over the computed alignment results.

### Some problems:
 
 * Added a seqan3::detail::deferred_crtp_base clas wrapper that allows to augment a crtp base class with traits before the class is instantiated with the derived class.
 * Will be used in combination with seqan3::detail::invoke_deferred_crtp_base

Code Example:

```cpp

template <typename derived_t, typename traits_t>
class my_base_class
{
  // implementation.
};

template <typename deferred_crtp_t>
class my_derived_class : public seqan3::detail::invoke_deferred_crtp_base<deferred_crtp_t, my_derived_class>
{
  // implementation.
};

int main()
{
    using deferred_crtp_t = seqan3::detail::deferred_crtp_base<my_base_class, my_traits>;
    using my_type = my_derived_class<deferred_crtp_t>;
}
```

 * Will be used in the alignment configuration to define traits to specialize algorithm policies

### The alignment configuration.
 * Before the alignment is computed the algorithm is configured based on the configurations given by the user.
 * The configured alignment is type erased in `std::function<result_t(seq1_t &&, seq2_t &&)>`. 
 * Allows to use runtime parameters in the configuration process.
 * The returned function caches data like the alignment matrix automaitcally
 * We can offer a pure configuration method, that returns the function object and the user can integrate it into his/hers own code without using `align_pairwise` function.

### The alignment policies
 * Logically separated units that only focus on one task
    * dynamic_programming_matrix_policy
    * affine_gap_init_policy
    * affine_gap_policy

 

 
