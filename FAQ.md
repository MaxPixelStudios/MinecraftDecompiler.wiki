**NOTE: This is under construction, and not available for reading for now.**

## How to deobfuscate mods?
1. Run `java -jar MinecraftDecompiler.jar -v 1.9.4 -s CLIENT -m 'joined.srg'`
2. Run `java -jar MinecraftDecompiler.jar -i 'mod.jar' -m 'joined.srg' -e 'output/1.9.4_client_deobfuscated.jar' -c *all*`