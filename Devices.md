# Devices
## Overview
Devices are data structures, that describe the electrical properties of an electric block. They aren't loaded like blocks, they always exist. This makes it possible to use them outside of loaded chunks.

Devices have a data storage object that is serialize-able to an NBT format. There is always only one device instance per type.
Devices aren't fully limited to only electrical behavior.

## Example device
```java
public class BuzzerDevice extends SimpleElectricalDevice {
    // Specify any data you want to store as fields
    public float temp;
    BuzzerBlockEntity be;

    public BuzzerDevice(Level level, BlockPos pos, DevicesSavedData deviceSD, SimulatedDeviceType<?> type) {
        super(level, pos, deviceSD, type);
    }

    @Override
    public void preTick(BridgeCollector bridges) {
        // Connect a 1kΩ resistor between nodes 0 and 1
        bridges.builder(pos)
                .resistor(0, 1, 1000);
    }

    @Override
    public void postTick(SimulationResults results) {
        // This is responsible for managing the BE and giving it data.
        if (this.be == null && level.isLoaded(pos))
            if (level.getBlockEntity(pos) instanceof BuzzerBlockEntity be)
                this.be = be;

        if (this.be != null) {
            if (this.be.isRemoved())
                this.be = null;
            else {
                // getVoltageAt returns the voltage difference between the specified nodes.
                // Don't calculate the difference on your own, as it breaks with micro-ticking.
                be.setVoltage(Math.abs(results.getVoltageAt(pos, 0, 1)));
            }
        }

        // This is responsible for the block's overcurrent behavior.
        // In this case, handleTemp turns the device to fire if the temperature reaches 550 units.
        // It will start to smoke at 400 units.
        float loss = (float) results.getHeatLoss(pos, 0, 1);
        this.temp = updateTemp(this.temp, Math.min(loss, 10000));
        handleTemp(level, pos, deviceSD, temp, 400, 550);
    }

    // Deserialize from NBT
    @Override
    public void read(CompoundTag tag) {
        temp = tag.getFloat("Temp");
    }

    // Serialize to NBT
    @Override
    public void write(CompoundTag tag) {
        tag.putFloat("Temp", this.temp);
    }
```

If you want a non-ticking device, use `SimpleNonTickingElectricalDevice`.

## Accessing devices
```java
// All is done through DevicesSavedData
DevicesSavedData deviceSD = DevicesSavedData.load(serverLevel);

// Get any device at pos or null
SimulatedDevice = deviceSD.getDevice(pos);

// Get device of clazz at pos or null
SimulatedDevice = deviceSD.getDevice(pos, MyDevice.class);

// Get all devices
Collection<SimulatedDevice> = deviceSD.getDevices();

// Get all devices of feature type
Collection<SimulatedDevice> = deviceSD.getDevices(MyDeviceFeatureTypes.MY_FEATURE_TYPE.get());

// Remove device
deviceSD.removeDevice(pos);
```



## Fields and methods

Base device fields
- `Level` `level`
- `BlockPos` `pos`
- `DevicesSavedData` `deviceSD` - Used for managing devices.
- `SimulatedDeviceType<?>` `type`

Base device methods
- `isValid()` - returns false if the device was removed.

Base device methods from `ElectricalDevice`
- `isValid()` - Returns false if the device was removed.
- `showOverheatingParticles(Level level, BlockPos pos)` - Shows smoking particles around the specified pos.
- `handleTemp(Level level, BlockPos pos, DevicesSavedData deviceSD, float temp, float smokeThreshold, float breakThreshold)` - Handles device explosion and smoking.
- `updateTemp(float temp, float heat)` - Base temperature computation implementation.
- `finalTempAt(float heat)` - Returns the final temperature value from updateTemp() at the specified heat.

Base device methods to override
- `shouldRemove(BlockState oldState, BlockState newState)` - If the device should be removed (replaced) when changing between those states.
- `onDestroy()` - Called when the device is removed.
- `update()` - General update to the device. Called when `DeviceSavedData#addDevice` is called on an already existing device of same type.
- `write(CompoundTag tag)` - Serialize to NBT.
- `read(CompoundTag tag)` - De-serialize from NBT.

Base device methods to override from `SimpleElectricalDevice`
- `preTick(BridgeCollector bridges)` - Called before the simulation. Each device creates connection between nodes.
- `postTick(SimulationResults results)` - Called after the simulation. Each device processes voltages, currents, etc.

Base device methods to override from `VirtualRedstoneDevice`
- `updateRedstoneInput(int power, Direction direction)` - Called when another device or block sends a redstone update.
- `getRedstonePower(Direction direction)` - Called to get the redstone output.
- `updateRedstoneOutput(@Nullable Direction direction)` - Not yet implemented.

## Device feature types

Devices are separated into feature types. CEE implements:
- `electrical`
- `ticking_electrical`

Those allow for separating devices into types.

Feature types are registered through the `DeferredRegister`:

```java
private static final DeferredRegister<DeviceFeatureType> DEVICE_FEATURE_TYPES =
        DeferredRegister.create(CEERegistries.SIMULATED_DEVICE_FEATURE_TYPE, "modid");

public static final DeferredHolder<DeviceFeatureType, DeviceFeatureType> MY_FEATURE_TYPE = DEVICE_FEATURE_TYPES.register("my_device_feature_type",
        () -> new DeviceFeatureType(MyInterfaceClass.class));
```

The feature type(s) of a specific device is identified by interfaces.

## Device registry

Register them through the `DeferredRegister`.

```java
private static final DeferredRegister<SimulatedDeviceType<?>> DEVICES =
        DeferredRegister.create(CEERegistries.SIMULATED_DEVICE_TYPE, "modid");

public static final DeferredHolder<SimulatedDeviceType<?>, SimulatedDeviceType<MyDevice>> CONNECTOR = DEVICES.register("my_device",
        () -> new SimulatedDeviceType<>(ResourceLocation.fromNamespaceAndPath("modid", "my_device"),
                ((type, level, pos, sd) ->
                        new MyDevice(level, pos, sd, type))));
```

1. Extend your device class with a `SimpleElectricalDeviceBlock<MyDevice>`
2. Specify the device type:
```java
    @Override
    public SimulatedDeviceType<MyDevice> getDevice() {
        return MySimulatedDevices.MY_DEVICE.get();
    }
```
3. Specify node positions:
```java
    // Using `NodeConfigurator`
    @Override
    public Map<Integer, Vec3> getNodePositions(Level level, BlockPos pos, BlockState state) {
        return CEENodeConfigurations.THREE_PHASE_BRUSH.getNodes(state.getValue(FACING).getOpposite());
    }

    @Override
    public Vec3 getNodePosition(Level level, BlockPos pos, BlockState state, int id) {
        return CEENodeConfigurations.THREE_PHASE_BRUSH.getNodePos(state.getValue(FACING).getOpposite(), id);
    }
```

```java
    public static final NodeConfigurator THREE_PHASE_BRUSH = new NodeConfigurator.Builder()
            .add(new Vec3(8/16f, 8/16f, 2/16f))
            .add(new Vec3(11/16f, 8/16f, 14/16f))
            .add(new Vec3(8/16f, 8/16f, 14/16f))
            .add(new Vec3(5/16f, 8/16f, 14/16f))
            .simple(); // Simple specifies the base direction is UP and works for all directions.
```

