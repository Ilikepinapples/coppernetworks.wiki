adding Copper Networks as a dependency:

refer to this https://support.modrinth.com/en/articles/8801191-modrinth-maven to set up the modrinth maven in your gradle. add this mod as a dependency with maven.modrinth:copper-networks:*insert version number here*
in fabric.mod.json add ("coppernetworks": "*") *excluding the brackets* in dependencies

Use of the API:

In your block entity:

import: 

import entity0.coppernetworks.copperNetworkPowerAPI;

import entity0.coppernetworks.CopperNetworkPowerClass;

implement: "copperNetworkPowerAPI"
add:     
CopperNetworkPowerClass copperPowerInstance = new CopperNetworkPowerClass();

@Override
public CopperNetworkPowerClass copperNetworkAPI() {
   return copperPowerInstance;
}

After that you can use blockEntity.copperNetworkAPI(). any of the following:

canConsume(long consumePower) - Returns true if the network contains equal to or greater than the amount of energy being consumed.

canGenerate(long genPower) - Returns true if the network can contain the amount of energy generated.

generate(long genPower) - Generates the amount of power set with no regard of whether or not the network can hold the energy. Recommend putting this in an if statement with canGenerate to ensure the network does not exceed capacity.

consume(long consumePower) - Consumes the amount of power set with no regard of whether or not the network contains enough energy. Recommend putting this in an if statement with canConsume to ensure the network does not consume energy it does not contain.

setNetworkmaxPower() - Sets the network's power to its maximum, can be used to avoid voiding all of the energy if a large amount is produced that only slightly gets above the energy cap.

PLEASE RUN:

blockEntity.copperNetworkAPI().cleanupNetwork();

After you have finished ALL of the power generation for the tick. 


Danger Zone:
These values are the direct variables stored by the blocks that implement the API, don't touch without a good reason:

copperNetworkAPI.networkPower[0] (The network power is stored in a single element array, long story - it has to be for things to work (it's actually a refrence to the variable in the copper networker.))

copperNetworkAPI.networkMaxPower - the max power a network can hold, changing this will not do anything other than break things.

Power recommendations:
10,000 power = 1 unit of power.
Note to self - find out how to javadoc