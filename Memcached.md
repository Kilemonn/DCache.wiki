## Limitations 

When using **MEMCACHED** please note that the **key_class** is restricted to only being a `java.lang.String`.

## Note

Configuring multiple `DCache` instances to use **MEMCACHED** will result in new connection factories and configurations to be created and used to interact with it, even if there are existing connections already.

