# 请帮忙翻译这个页面
## Path
`config/asyncparticles/asyncparticles-mixin.properties`
## Default
```properties
particle$noLightCache=dev.shadowsoffire.gateways.client.GatewayParticle,\
com.chailotl.particular.particles.FireflyParticle,com.lowdragmc.photon.client.gameobject.FXObject,\
net.diebuddies.minecraft.weather.WeatherParticle

particle$noCulling=pigcart.particlerain.particle.GroundFogParticle,\
com.lowdragmc.photon.client.gameobject.FXObject

particle$lockRequired=yesman.epicfight.client.particle.TrailParticle,\
com.dfdyz.epicacg.client.particle.BloomTrailParticle,\
com.brandon3055.draconicevolution.client.render.effect.ExplosionFX,\
com.brandon3055.draconicevolution.client.render.effect.CrystalFXWireless,\
com.lowdragmc.photon.client.gameobject.emitter.Emitter,\
com.lowdragmc.photon.client.gameobject.emitter.particle.ParticleEmitter,\
com.lowdragmc.photon.client.gameobject.emitter.beam.BeamEmitter,\
com.lowdragmc.photon.client.gameobject.emitter.trail.TrailEmitter

particle$lockProvider=yesman.epicfight.client.particle.TrailParticle,\
com.dfdyz.epicacg.client.particle.BloomTrailParticle,\
com.brandon3055.draconicevolution.client.render.effect.ExplosionFX,\
com.brandon3055.draconicevolution.client.render.effect.CrystalFXWireless,\
com.lowdragmc.photon.client.gameobject.FXObject

replaceRandom=appeng.client.render.effects.LightningArcFX,\
appeng.client.render.effects.LightningFX

safeLegacyRandomSource=false
```
### 'particle$noCulling'
- 对特定的粒子类禁用剔除
### 'particle$noLightCache'
- 对特定的粒子类禁用光照缓存
### 'particle$lockProvider' and 'particle$lockRequired'
- 提供锁或需要加锁的粒子类
- 用于在`tick`和`render`方法上加一个自旋锁
- 有时一个类不会同时实现`tick`和`render`方法，此时需要：
  - 将实现了实现`tick`或`render`方法的**最终子类**加入'particle$lockRequired'
  - 将实现了实现`tick`或`render`方法的**最终子类**的**最小公共父类**加入'particle$lockProvider'
### 'replaceRandom'
- 替换随机数源
  - 原版的默认随机数源有线程安全检查，与一些模组一同使用会引发崩溃
  - 大多数时候线程安全检查是不必要的，因为即使导致产生了相同随机数也几乎不会影响游戏行为
  - 将创建了默认随机数源的类填入这里以禁用检查
### 'safeLegacyRandomSource'
- 使`LegacyRandomSource`线程安全
  - 备用方案，优先尝试 'replaceRandom'
## 实现原理
在预启动阶段读取原始Mixin类文件的字节码，修改其目标类和类名，生成一份字节码。  

因为Mixin的本质不是Java类，不会被JVM加载，因此只需保存一个“生成的完整类名->byte[]”的Map即可(未来可能会将它持久化以减少内存占用)，且不需要严格遵守类文件格式。  

每个`xxx.mixins.json`对应一个`MixinConfig`和`IMixinConfigPlugin`。  

`IMixinConfigPlugin`可以通过`getMixins`方法提供一份额外Mixin类的短名列表。  

Mixin被应用时会从`MixinConfig`拿到`MixinService`拿到`ClassBytecodeProvider`，调用`getClassNode`，入参为Mixin的完整内部类名，其中就包括我们在`getMixins`提供的额外Mixin类。  

将我们的`xxx.mixins.json`对应的`MixinConfig`中的`MixinService`替换为我们的包装对象，这样在调用`getClassNode`方法时，先检查类名是否包含在上文提到的Map中，如果在，就返回修改过的字节码，转为`ClassNode`。这样我们运行时生成的Mixin类就会被应用，从而达到修改目标类的目的。  

另外还需要通过MixinSquared的MixinCanceller取消原始Mixin的注入。  

具体实现见[此处](https://github.com/Harveykang/AsyncParticles/tree/1.20.1/2.0-dev/common/src/main/java/fun/qu_an/minecraft/asyncparticles/client/coremod/mixin_extension/target_modifier)。

# The following content was translated by [Qwen 3](https://qwenlm.github.io/blog/qwen3/).

### 'particle$noCulling'
- Disables culling for specific particle classes

### 'particle$noLightCache'
- Disables light caching for specific particle classes

### 'particle$lockProvider' and 'particle$lockRequired'
- Particle classes that provide or require a lock
- Used to add a spinlock to the `tick` and `render` methods
- Sometimes a class does not implement both `tick` and `render` methods, in which case:
  - Add the **final subclass** that implements either `tick` or `render` to `'particle$lockRequired'`
  - Add the **minimal common parent class** of that **final subclass** to `'particle$lockProvider'`
### 'replaceRandom'
- Replace default random number source
  - The vanilla random number generator includes thread-safety checks, which may cause crashes when used with certain mods.
  - In most cases, these thread-safety checks are unnecessary — even if they result in duplicate random values, it won't affects game behaviors.
  - Add the names of classes that create the default random instance here to disable the check.
### 'safeLegacyRandomSource'
- Make `LegacyRandomSource` thread-safe  
  - Alternatively, prefer 'replaceRandom' first.

## Implementation Details

During the pre-launch phase, the bytecode of the original Mixin class file is read. The target class and class name are modified to generate new bytecode.

Since Mixins are not actual Java classes and will not be loaded by the JVM, it's sufficient to maintain a Map from generated full class names to byte arrays (in the future, this may be persisted to reduce memory usage), and there is no strict need to follow the class file format.

Each `xxx.mixins.json` corresponds to a `MixinConfig` and an `IMixinConfigPlugin`.

The `IMixinConfigPlugin` can provide an additional list of mixin via the `getMixins` method.

When a Mixin is applied, it retrieves the `MixinService` from the `MixinConfig`, then gets the `ClassBytecodeProvider`, and calls `getClassNode`. The parameter is the full internal name of the applying Mixin. The additional Mixins also pass through here.

By replacing the `MixinService` in the `MixinConfig` corresponding to our `xxx.mixins.json` with our wrapper object, during the call to `getClassNode`, we first check whether the class name exists in the aforementioned Map. If so, we return the modified bytecode converted into a `ClassNode`. This allows our runtime-generated Mixin classes to be applied, thus achieving the goal of modifying the target class.

Additionally, the original Mixin injection must be canceled using MixinSquared's `MixinCanceller`.

The specific implementation can be found [here](https://github.com/Harveykang/AsyncParticles/tree/1.20.1/2.0-dev/common/src/main/java/fun/qu_an/minecraft/asyncparticles/client/coremod/mixin_extension/target_modifier).