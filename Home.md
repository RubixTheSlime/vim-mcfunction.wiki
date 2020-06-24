Welcome to the vim-mcfunction wiki!
This plugin for vim is still in development, but things are definitely starting to calm down.

![vim-mcfunction sample](https://previews.dropbox.com/p/thumb/AA3RyMmbsZ7-tSHvHpV23BAb8BBmUixWnmDMxghA_hEh7mN7gszR8jYHbc5mWvfse6sLSfrM2_ON4kb2V_EPgv5-38Srg2xZyaJHvxv4sJ_XZmv0sJthaG4FVVD_VOulaxN31H6bFAshtE0jPflWWErLSRxFLErWpkVVMRRPB3b2e87TCpUR62e3h_TnKns72akv0fhZt_-RfAF6GojNa-G6BiOKimXGxeq1Irc5-Y9HnU9epr6VZU6maZ2U3wdIKqLC2BZGebMYySic9Miw7vXHyVijYUNyT9YGcV5-1cXGEIDl1HBz2tu_oRRTeXTxPsCS4SJsUOb9DqC-CC4RocqG9WZaDkb9S6TBbcXDBiGKOg/p.png?fv_content=true&size_mode=5)

Here's some exciting features that will hopefully be added:
- Tab auto-complete
- NBT and JSON keyword highlighting
    - For example, `{Enchantments:[{id:mending,lvl:1,NoAI:1b}]}` would recognize `Enchantments` as a legitimate NBT key, as well `id` and `lvl`, but also that `NoAI`, while a legitimate NBT key, is not valid given the location. Furthermore, it would highlight the value for `id` as an enchantment, while in `{Item:{id:dirt}}` it would highlight as an item. In other words, it'll be *very* smart.
    - If tab auto-complete gets implemented, the plan is for it to apply to these as well.
- Nested NBT/JSON highlighting
    - NBT, JSON, or commands that appear inside one of the others would highlight as themselves. It's rather hard to explain but let's just say it would make `setblock ~ ~ ~ minecraft:oak_sign{Text1:'{"text":"git gud","clickEvent":{"action":"run_command","value":"give @s netherite_pickaxe{Enchantments:[{id:efficiency,lvl:32767}],display:{Name:\'{\\"color\\":\\"red\\",\\"text\\":\\"Destroyer\\"}\'}}"}}'}` a bit more manageable. (The command places a sign that when clicked, gives you an enchanted named netherite pickaxe)
- Some other tools to make it easier to make Minecraft datapacks