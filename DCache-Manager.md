Currently the `DCacheManager` is just a holder class for all of the `DCache` instances.
Providing you another mechanism to retrieve the `DCache` instances.
It can be wired in just like any other bean.

E.g.
```java
// @DependsOn(DCacheConfiguration.DCACHE_CACHE_MANAGER) - this may be required
public class AClass {
    @Autowired
    private DCacheManager manager;
}
```
