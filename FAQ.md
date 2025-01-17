**NOTE: This is under construction, and not available for reading for now.**

## How to deobfuscate mods?
1. Run `java -jar MinecraftDecompiler.jar -v <mc version> -s CLIENT -m 'obf2srg.srg'`
2. Run `java -jar MinecraftDecompiler.jar -i 'mod.jar' -m 'srg2mcp.srg' -e 'output/<mc version>_client_deobfuscated.jar' -c *all*`