## General Introduction to the design of AndJoin
there are 4 layers in class definition:
1. Tester
2. TestRunner
3. iDevice
4. AdbClient and ViewClient

their relationship:
Tester uses TestRunner(iDevice(AdbClient) uses ViewClient)

For a real deployment, AppTester(Tester) and AppTestRunner(TestRunner) need to be implemented so that they can extend the base classes to have App specific logic.

## Thread Support
To support multiple test devices, TestRunner implements thread module.