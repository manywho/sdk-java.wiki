DI Container
============

Currently the SDK is locked to using the HK2 container shipped with Jersey 2, but it supplies quite a few handy things
that are available for you to inject in your service:

## Factories

* [JedisPoolFactory](#jedis-pool-factory)
* [ObjectMapperFactory](#object-mapper-factory)

## Classes

* [ActionParser](#action-parser)
* [ExceptionMapperProvider](#exception-mapper-provider)
* [ObjectBuilder](#object-builder)
* [PropertyCollectionParser](#property-collection-parser)
* [RunService](#run-service)
* [RedisConfiguration](#redis-configuration)
* [ServiceConfiguration](#service-configuration)
* [ServiceConfigurationDefault](#service-configuration-default)
* [ServiceConfigurationEnvironmentVariables](#service-configuration-environment-variables)
* [ServiceConfigurationProperties](#service-configuration-properties)
* [TypeBuilder](#type-builder)
* [TypeParser](#type-parser)

### <a name="action-parser"></a>ActionParser

* Scope: `Singleton`

### <a name="exception-mapper-provider"></a>ExceptionMapperProvider

### <a name="jedis-pool-factory"></a>JedisPoolFactory

* Scope: `Singleton`
* Injects: `redis.clients.jedis.JedisPool`

This created `JedisPool` instance is configured using whichever implementation of `RedisConfiguration` is in the DI
container.

### <a name="object-builder"></a>ObjectBuilder

* Scope: `Singleton`

### <a name="object-mapper-factory"></a>ObjectMapperFactory

* Scope: `Singleton`
* Injects on `com.fasterxml.jackson.databind.ObjectMapper`
* Ranked: 1

### <a name="property-collection-parser"></a>PropertyCollectionParser

* Scope: `Singleton`

### <a name="run-service"></a>RunService

### <a name="redis-configuration"></a>RedisConfiguration

* Scope: `Singleton`
* Ranked: 1

### <a name="service-configuration"></a>ServiceConfiguration

* Ranked: 1

### <a name="service-configuration-default"></a>ServiceConfigurationDefault

### <a name="service-configuration-environment-variables"></a>ServiceConfigurationEnvironmentVariables

### <a name="service-configuration-properties"></a>ServiceConfigurationProperties

* Scope: `Singleton`

### <a name="type-builder"></a>TypeBuilder

* Scope: `Singleton`

### <a name="type-parser"></a>TypeParser

* Scope: `Singleton`

