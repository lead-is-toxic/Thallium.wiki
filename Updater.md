Thallium's Updater is a powerful tool for updating the player's items.

It runs whenever the player relogs or runs `/trigger tl.update`, sorts through every slot in the player's inventory, allowing to check for item predicates (most of the time, a custom data id), replacing that slot with a given loot table.

<details>
<summary>It then takes the old components from that slot and re-adds them, the components chosen mostly being defined by a default list. (Dropdown)</summary>

minecraft:enchantments<br>
minecraft:stored_enchantments<br>
minecraft:damage<br>
minecraft:repair_cost<br>
minecraft:custom_name<br>
minecraft:bundle_contents<br>
minecraft:charged_projectiles<br>
</details>

This behaviour can be modified with ARGs.
