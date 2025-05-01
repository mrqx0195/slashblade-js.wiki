# 简体中文
简体中文 | [English](https://github.com/mrqx0195/slashblade-js/wiki/Code-Example#english)

这是一个基本示例：

```javascript
// priority: 0

/* Server Side */

// 当拔刀剑判定是否为魔化状态时，如果是非魔化状态，则消耗10耀魂值进入充能状态
SlashBladeJSEvents.powerBlade(event => {
    let state = BladeState.of(event.blade)
    let proudsoul = state.proudSoulCount
    if (!event.isPowered() && proudsoul >= 10) {
        state.setProudSoulCount(proudsoul - 10)
        event.setPowered(true)
    }
    event.user.tell("ProudSoul: " + proudsoul) // 顺便告诉玩家当前耀魂值
})

// 这是一个自定义的拔刀剑配方
ServerEvents.recipes(event => {
    event.recipes.slashblade.slashblade_shaped_recipe("slashblade:slashblade", [
        "ABA",
        "CSC",
        "ABC"
    ], {
        "S": SlashBladeIngredient.of(
            SlashBladeRequestDefinition.name("slashblade:fox_black") // 前置刀要求
                .killCount(233) // 杀敌数要求
                .proudSoul(114514) // 耀魂数要求
                .refineCount(10) // 精炼数要求
                .addEnchantment(SBEnchantmentDefinition.of("minecraft:power", 2)) // 附魔要求
                .build() // 别忘了.build()
        ),
        "A": "minecraft:golden_apple", // 其他材料，就像写原版配方一样
        "B": "#forge:bones",
        "C": "minecraft:cake",
    }, "slashblade:fox_white"/* 合成出的刀的ID */)
})

// 创建一把属于你的刀
ServerEvents.highPriorityData(event => {
    let customBlade = SBSlashBladeDefinition.of("kubejs:test_blade", // 你的刀的ID
        SBRenderDefinition.newInstance() // 渲染属性
            .effectColor(2039347) // 设置刀光颜色（十六进制RGB转十进制）
            .standbyRenderType(SBCarryType.DEFAULT) // 待命时位置
            .modelName("kubejs:model/named/test_blade.obj") // ./kubejs/assets/kubejs/model/named/test_blade.obj
            .textureName("kubejs:model/named/test_blade.png") // ./kubejs/assets/kubejs/model/named/test_blade.png
            .build(), // 别忘了.build()
        SBPropertiesDefinition.newInstance()
            .maxDamage(666) // 最大耐久值
            .baseAttackModifier(999) // 基础攻击力
            .slashArtsType("slashblade:void_slash") // 设置特殊攻击（Special Attack）
            .addSpecialEffect("slashblade:wither_edge") // 增加特殊效果（Special Effect）
            .defaultSwordType([SBSwordType.FIERCEREDGE, SBSwordType.BEWITCHED]) // 设置刀的类型
            .build(), // 别忘了.build()
        [ // 设置刀的自带附魔
            SBEnchantmentDefinition.of("minecraft:power", 5),
            SBEnchantmentDefinition.of("minecraft:unbreaking", 10)
        ]
    )

    // 添加进游戏
    event.addJson("kubejs:slashblade/named_blades/test_blade.json", SBSlashBladeDefinition.toJSON(customBlade))
})
```

# English
[简体中文](https://github.com/mrqx0195/slashblade-js/wiki/Code-Example#简体中文) | English

This is a basic example:
```javascript
// priority: 0

/* Server Side */

// When Slashblade checks power state: If not powered, consume 10 ProudSoul to enter charged state
SlashBladeJSEvents.powerBlade(event => {
    let state = BladeState.of(event.blade)
    let proudsoul = state.proudSoulCount
    if (!event.isPowered() && proudsoul >= 10) {
        state.setProudSoulCount(proudsoul - 10)
        event.setPowered(true)
    }
    event.user.tell("ProudSoul: " + proudsoul) // Notify player of current ProudSoul value
})

// A custom Slashblade recipe
ServerEvents.recipes(event => {
    event.recipes.slashblade.slashblade_shaped_recipe("slashblade:slashblade", [
        "ABA",
        "CSC",
        "ABC"
    ], {
        "S": SlashBladeIngredient.of(
            SlashBladeRequestDefinition.name("slashblade:fox_black") // Required base blade
                .killCount(233) // Kill count requirement
                .proudSoul(114514) // ProudSoul requirement
                .refineCount(10) // Refinement count requirement
                .addEnchantment(SBEnchantmentDefinition.of("minecraft:power", 2)) // Enchantment requirement
                .build() // Don't forget to .build()
        ),
        "A": "minecraft:golden_apple", // Other materials (like vanilla recipes)
        "B": "#forge:bones",
        "C": "minecraft:cake",
    }, "slashblade:fox_white"/* Resulting blade ID */)
})

// Create your custom blade
ServerEvents.highPriorityData(event => {
    let customBlade = SBSlashBladeDefinition.of("kubejs:test_blade", // Your blade ID
        SBRenderDefinition.newInstance() // Render properties
            .effectColor(2039347) // Blade effect color (hex RGB to decimal)
            .standbyRenderType(SBCarryType.DEFAULT) // Sheathed position
            .modelName("kubejs:model/named/test_blade.obj") // Path: ./kubejs/assets/kubejs/model/named/test_blade.obj
            .textureName("kubejs:model/named/test_blade.png") // Path: ./kubejs/assets/kubejs/model/named/test_blade.png
            .build(), // Don't forget to .build()
        SBPropertiesDefinition.newInstance()
            .maxDamage(666) // Max durability
            .baseAttackModifier(999) // Base attack damage
            .slashArtsType("slashblade:void_slash") // Set special attack
            .addSpecialEffect("slashblade:wither_edge") // Add special effect
            .defaultSwordType([SBSwordType.FIERCEREDGE, SBSwordType.BEWITCHED]) // Set blade types
            .build(), // Don't forget to .build()
        [ // Default enchantments
            SBEnchantmentDefinition.of("minecraft:power", 5),
            SBEnchantmentDefinition.of("minecraft:unbreaking", 10)
        ]
    )

    // Register to game
    event.addJson("kubejs:slashblade/named_blades/test_blade.json", SBSlashBladeDefinition.toJSON(customBlade))
})
```