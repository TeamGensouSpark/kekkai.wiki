# 注解注册

注解注册依赖于反射，如果你有性能洁癖，可以选择常规注册方法。

该功能的所有代码位于`io.github.teamgensouspark.kekkai.annotation`

## 标记符卡实体

`name`是必选项，为你的符卡名称，`spellcard`和`characterFullName`可选，不填就为下方代码默认值，如果对应的`TouhouCharacter`没有找到，会返回一个`null`。

```java
package io.github.teamgensouspark.kekkai.example.spellcard;

//...

@SpellcardHandler(name = "example_spellcard",spellcard = SpellcardBase.class, characterFullName = "REIMU_HAKUREI")
public class MySpellCardEntity extends SpellcardEntity {

    public MySpellCardEntity(Spellcard spellcard, EntitySpellcard cardEntity, Option<EntityLivingBase> target) {
        super(spellcard, cardEntity, target);
    }

    @Override
    public void onSpellcardUpdate() {}

}

```

## 传递包名

你传递一个符卡实体类所在包的包名给`HanderDeclear`，传递的时机可以是`FMLPreInitializationEvent`，传递之后，`HanderDeclear`会在注册符卡时扫描这个包下的所有被标记了`SpellcardHandler`注解的类并完成注册（不扫描子目录）

```java
@EventHandler
public static void PreInit(FMLPreInitializationEvent event) {
    HanderDeclear.SPELLCARD_PACKAGES.add("io.github.teamgensouspark.kekkai.example");
}
```

