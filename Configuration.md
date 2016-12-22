JOML provides some configuration via JVM System Properties to change the behaviour of certain operations at runtime.

## Properties

| Property      | Description   | Values  | Default |
| ------------- |---------------| --------|---------|
| joml.debug    | Performs checks that impact performance but don't crash the JVM, such as checking whether only _direct_ NIO Buffers are used when 'joml.nounsafe' is not set and sun.misc.Unsafe is available. | true (implicit), false | false |
| joml.nounsafe | Whether _not_ to use sun.misc.Unsafe to accelerate memory copy operations, even if it is available. *Please note that using `joml.nounsafe` will result in performance degradations of many operations, especially copying memory from/to arrays, NIO buffers and JOML objects* | true (implicit), false | false |
| joml.fastmath | Whether fast approximations of some java.lang.Math operations should be used, most notably sin/cos. See the JavaDoc of the class [org.joml.Math](http://joml-ci.github.io/JOML/apidocs/org/joml/Math.html) for more information. | true (implicit), false | false |
| joml.sinLookup | If joml.fastmath is used, then this controls whether to use a lookup table implementation of the sin/cos approximation. If false, then an arithmetic approximation is used. See the JavaDoc of the class [org.joml.Math](http://joml-ci.github.io/JOML/apidocs/org/joml/Math.html) for more information. | true (implicit), false | false |
| joml.sinLookup.bits | If joml.sinLookup is used, then this controls the size of the lookup table. Lower values reduce the table size but lead to less accurate approximations. | integer | 14 |
| joml.noproxy | When calling `toImmutable()` on instances whose classes support immutable views, the call will not create a new delegating proxy instance but just return `this`. Enabling this setting is recommended when deploying production code which makes use of enforced immutability via `toImmutable()` in order to avoid the allocation cost and the additional indirection/delegation. | true (implicit), false | false |

## Examples

To disable the use of sun.misc.Unsafe:

`java -Djoml.nounsafe -jar yourapp.jar`

To use fast lookup table approximations of sin/cos with 10 bits of table size:

`java -Djoml.fastmath -Djoml.sinLookup -Djoml.sinLookup.bits=10 -jar yourapp.jar`