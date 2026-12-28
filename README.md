# Paid TP (Fabric 26.4.1, server-side)

## Build (needs JDK 25)
    ./gradlew build          (Windows: gradlew.bat build)
Put build/libs/paidtp-1.0.0.jar in the server's mods folder, with Fabric API.
Geyser and Floodgate are needed only for Bedrock players.

## Commands
/setdest <name>   save where you're standing (max 10)
/paytp <name>     teleport for 2 diamonds
/paytp            Bedrock: menu. Java: list
/listdest, /deldest <name>
