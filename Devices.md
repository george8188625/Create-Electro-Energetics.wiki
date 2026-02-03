# Devices
### Overview
Devices are data structures, that describe the electrical properties of an electric block. They aren't loaded like blocks, they always exist. This makes it possible to use them outside of loaded chunks.

Devices have a data storage object that is serialize-able to an NBT format. There is always only one device instance per type.

### Ticking
Devices have are ticked two times:
- `preTick` - Called before the simulation. Each device creates connection between nodes.
- `postTick` - Called after the simulation. Each device processes voltages, currents, etc.

### Data Storage
Devices can store data using objects. Each device also specifies how to serialize this object into an NBT format. There is always one data holder object per block.

### Example Device
```java
// Specify the data holder object in the type parameter.
public class MyDevice extends SimulatedDevice<MyDevice.DataHolder> {

    public MyDevice(ResourceLocation id) {
        super(id);
    }

    @Override
    public void preTick(BlockPos pos, Level level, BridgeCollector bridges, DataHolder extraData) {
        // Connects its 0 and 1 nodes with the resitance stored in it's data holder object.
        bridges.builder(pos)
                .resistor(0, 1, extraData.resistance);
    }

    @Override
    public void postTick(BlockPos pos, Level level, SimulationResults results, DataHolder extraData) {
        // This is the voltage between nodes 0 and 1:
        double voltage = results.getVoltageAt(pos, 0, 1);
    }

    // Read your data holder object from an NBT format.
    @Override
    public DataHolder read(CompoundTag tag) {
        DataHolder dataHolder = new DataHolder();
        dataHolder.resistance = tag.getDouble("Resistance");
        return dataHolder;
    }

    // Write your data holder object into an NBT format.
    @Override
    public CompoundTag write(DataHolder extraData) {
        CompoundTag tag = new CompoundTag();
        tag.putDouble("Resistance", extraData.resistance);
        return tag;
    }

    // Your data holder object:
    public static class DataHolder {
        public double resistance;
    }
}
```

### Registration
Register them like this
```java
public static final SimulatedDevice<?> MY_DEVICE = CEESimulatedDevices.register(new MyDevice(MyMod.rl("my_device")));
```
