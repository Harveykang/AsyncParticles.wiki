# 请帮忙翻译这个页面
# Since I'm not a native English speaker, I'll write this page in Chinese first. Please help me translate it.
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
### 实现原理
在预启动阶段读取原始Mixin类文件的字节码，修改其目标类和类名，生成一份字节码。  
因为Mixin的本质不是Java类，不会被JVM加载，因此只需保存一个“生成的完整类名->byte[]”的Map即可(未来可能会将它持久化以减少内存占用)，且不需要严格遵守类文件格式。  
每个`xxx.mixins.json`对应一个`MixinConfig`和`IMixinConfigPlugin`。  
`IMixinConfigPlugin`可以通过`getMixins`方法提供一份额外Mixin类的短名列表。  
Mixin被应用时会从`MixinConfig`拿到`MixinService`拿到`ClassBytecodeProvider`，调用`getClassNode`，入参为Mixin的完整内部类名，其中就包括我们在`getMixins`提供的额外Mixin类。  
将我们的`xxx.mixins.json`对应的`MixinConfig`中的`MixinService`替换为我们的包装对象，这样在调用`getClassNode`方法时，先检查类名是否包含在上文提到的Map中，如果在，就返回修改过的字节码，转为`ClassNode`。这样Mixin处理程序就会去应用我们运行时生成的Mixin类，从而达到修改目标类的目的。  
另外还需要通过MixinSquared的MixinCanceller取消原始Mixin的注入。  
具体实现见[此处](https://github.com/Harveykang/AsyncParticles/tree/1.20.1/2.0-dev/common/src/main/java/fun/qu_an/minecraft/asyncparticles/client/coremod/mixin_extension/target_modifier)。