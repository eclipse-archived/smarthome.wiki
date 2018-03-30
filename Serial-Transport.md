# Wrapper implementations

This is a short summary about serial communication implementations and about compatible wrappers.

* impl. [nrjavaserial]: `org.eclipse.smarthome.io.transport.serial.rxtx`
* impl. [dkcomm]: `org.eclipse.smarthome.io.transport.serial.javacomm`
* impl. [purejavacomm]: needs to be checked
* impl. [jSerialComm]: needs to be checked
* impl. [serial.io]: needs to be checked
* impl. [java-simple-serial-connector]: needs to be checked
* impl. [spsw]: needs to be checked



Have also a look at: https://github.com/eclipse/smarthome/pull/5313#discussion_r178335104



[nrjavaserial]: https://github.com/NeuronRobotics/nrjavaserial/blob/9a407b820606ff15504244c17adec2d57ba60897/src/main/java/gnu/io/RXTXPort.java#L411
[dkcomm]: https://github.com/eclipse/kura/blob/4e6a658af9806ff43c6b7b417593143075b810a7/target-platform/org.eclipse.soda.dk.comm-parent/org.eclipse.soda.dk.comm/src/main/java/org/eclipse/soda/dk/comm/NSSerialPort.java#L454
[purejavacomm]: https://github.com/nyholku/purejavacomm/blob/b04846a/src/purejavacomm/PureJavaSerialPort.java#L355
[jSerialComm]: https://github.com/Fazecast/jSerialComm/blob/be4eb53/src/main/java/com/fazecast/jSerialComm/SerialPort.java#L744
[serial.io]: https://serialio.com/products/serialport/JavaDoc/Serialio/SerialPort.html#setTimeoutRx(int)
[java-simple-serial-connector]: https://github.com/scream3r/java-simple-serial-connector/blob/e56d39f/src/java/jssc/SerialPort.java
[spsw]: https://github.com/aploese/spsw