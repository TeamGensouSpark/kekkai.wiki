# 接口

## 注意：此功能仍在测试中，会引起前后端参数不同步，请勿使用！

## 实现原理

其实就是利用Mixin把私有变量，getter，setter一并加入一个类中，调用的时候再把实例类型转换为接口，以此绕过编译检查，没什么特别的。

## 为什么需要接口

DanmakuCore里面有些类在Katrix设计的时候有些许疏忽，导致了许多功能难于实现，例如用ShotData传递一个Spellcard的target属性以此来对目标实体进行弹幕追踪等操作。

Katrix给出的方案如下👇

```
IIRC living entities have a target field or something. Spellcards also have the same.
As for stuff launched from the player, you'll have to maybe add that data with a capability to the user. Sadly one of the oversights with the old system.
```

但使用user的属性会出现一些不确定性，这个属性在某种意义上来说是可变动的，于是我才采用了这样一个解决方案。

## 例：使用IContainsSpellcardEntity来传递SpellcardEntity获取target

### 直接使用

直接使用需要进行多次cast，需要找到一个非final的父类

```java
IContainsSpellcardEntity icse_shotData = (IContainsSpellcardEntity) (AbstractShotData) shotData;

//code here
```


### KekkaiHelper

KekkaiHelper里有一系列静态方法可供调用，使用它们，你就无需进行多次cast。

```java
KekkaiHelper.setSpellcardEntity(...)
KekkaiHelper.hasSpellcardEntity(...)
KekkaiHelper.getSpellcardEntity()
```

## 创建接口

```java
@Mixin(value = ShotData.class, remap = false)
public abstract class MixinShotData implements IContainsSpellcardEntity, IContainsObjectMap {
    private SpellcardEntity spellcard = null;
    private Map<String, Object> objMap = new HashMap<String, Object>();

    public SpellcardEntity getSpellcardEntity() {
        return this.spellcard;
    };

    public ShotData setSpellcardEntity(SpellcardEntity spellcard) {
        this.spellcard = spellcard;
        return (ShotData) (Object) this;
    };

    public Boolean hasSpellcardEntity() {
        if (spellcard != null) {
            return true;
        }
        return false;
    };

    public Map<String, Object> getMap() {
        return objMap;
    };

    public void writeKeyIntoMap(String key, Object value) {
        objMap.put(key, value);
    };

    public Object getValueFromMap(String key) {
        return objMap.get(key);
    };

}
```

