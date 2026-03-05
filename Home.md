# adding Copper Networks as a dependency:

refer to this https://support.modrinth.com/en/articles/8801191-modrinth-maven to set up the modrinth maven in your gradle. add this mod as a dependency with maven.modrinth:copper-networks:*insert version number here*
in fabric.mod.json add ("coppernetworks": "*") *excluding the brackets* in dependencies

***

# **Use of the API:**

### For Storage:
import entity0.coppernetworks.API.CopperStorageAPI;
and then implement CopperStorageAPI
then simply define the storage capacity of the storage by returning it from the getstoragevalue method that the interface requires.

***

### For Powered Blocks:
****Make sure this does not run on the client by putting all logic which uses this api in an if (!world.isclient) {} block.****


import entity0.coppernetworks.API.CopperPowerAPI;
and then implement CopperPowerAPI
this will require you to implement methods to save network values and get network values to the blockentity, these values **need to be persistent** and **can be null** (there's an example of how to handle this at the bottom of this page) indicating that there is no connected network (this also needs to be saved) handle this in whatever way you want.

Methods provided by the API:
the server object can be gotten from the serverworld object

generateIfCan(MinecraftServer server, long power)
Generates the given power if it can.

consumeIfCan(MinecraftServer server, long power)
Consumes the given power if it can.



canGenerate(MinecraftServer server, long power)
returns true if the given power can be added to the network.

canConsume(MinecraftServer server, long power)
returns true if the given power can be removed from the network.

generate(MinecraftServer server, long power)
adds power to network whether it should or not

consume(MinecraftServer server, long power)
removes power from network whether it should or not

***

### For items:

import entity0.coppernetworks.API.ItemCopperPowerAPI;
and then implement ItemCopperPowerAPI

Methods provided by the API:
the server object can be gotten from the serverworld object

generateIfCan(MinecraftServer server, Long power, BlockPos posoftheitem, ServerWorld world)
Generates the given power if it can.

consumeIfCan(MinecraftServer server, Long power, BlockPos posoftheitem, ServerWorld world)
Consumes the given power if it can.



canGenerate(MinecraftServer server, Long power, BlockPos posoftheitem, ServerWorld world)
returns true if the given power can be added to the network.

canConsume(MinecraftServer server, Long power, BlockPos posoftheitem, ServerWorld world)
returns true if the given power can be removed from the network.

generate(MinecraftServer server, Long power, BlockPos posoftheitem, ServerWorld world)
adds power to network whether it should or not

consume(MinecraftServer server, Long power, BlockPos posoftheitem, ServerWorld world)
removes power from network whether it should or not

***
### Power recommendations:
500 power = 1 unit of power.
Note to self - javadoc this

An example for saving UUIDs in the powered block:

>     @Override
>     protected void readNbt(NbtCompound nbt, RegistryWrapper.WrapperLookup registryLookup) {
>         boolean readvalid = nbt.getBoolean("isvalid");
>         UUID readnbt = nbt.getUuid("netUUID");
>         if (readvalid) {
>             uuid = readnbt;
>         } else {
>             uuid = null;
>         }
>     }

>     @Override
>     protected void writeNbt(NbtCompound nbt, RegistryWrapper.WrapperLookup registryLookup) {
>         if (null != uuid) {
>             nbt.putBoolean("isvalid", true);
>             nbt.putUuid("netUUID", uuid);
>         } else {
>             nbt.putBoolean("isvalid", false);
>             nbt.putUuid("netUUID", UUID.randomUUID());
>         }
>     }