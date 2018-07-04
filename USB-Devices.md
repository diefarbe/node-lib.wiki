## The das keyboard 5q shows up as the following:

### on mac (with node-hid)

```json
[{ vendorId: 9456,
  productId: 8224,
  path:
   'IOService:/AppleACPIPlatformExpert/PCI0@0/AppleACPIPCI/XHC1@14/XHC1@14000000/HS01@14100000/5Q RGB Mechanical Keyboard@14100000/HID Device@1/IOUSBHostHIDDevice@14100000,1',
  serialNumber: '0000000000000000',
  manufacturer: 'Das Keyboard',
  product: '5Q RGB Mechanical Keyboard',
  release: 2,
  interface: -1,
  usagePage: 12,
  usage: 1 },
{ vendorId: 9456,
  productId: 8224,
  path:
   'IOService:/AppleACPIPlatformExpert/PCI0@0/AppleACPIPCI/XHC1@14/XHC1@14000000/HS01@14100000/5Q RGB Mechanical Keyboard@14100000/HID Keyboard / Mouse@2/IOUSBHostHIDDevice@14100000,2',
  serialNumber: '0000000000000000',
  manufacturer: 'Das Keyboard',
  product: '5Q RGB Mechanical Keyboard',
  release: 2,
  interface: -1,
  usagePage: 65441,
  usage: 165 },
{ vendorId: 9456,
  productId: 8224,
  path:
   'IOService:/AppleACPIPlatformExpert/PCI0@0/AppleACPIPCI/XHC1@14/XHC1@14000000/HS01@14100000/5Q RGB Mechanical Keyboard@14100000/HID Device@0/IOUSBHostHIDDevice@14100000,0',
  serialNumber: '0000000000000000',
  manufacturer: 'Das Keyboard',
  product: '5Q RGB Mechanical Keyboard',
  release: 2,
  interface: -1,
  usagePage: 1,
  usage: 6 }]
```


```json
{ vendorId: 9456,
  productId: 8224,
  path: '/dev/hidraw4',
  serialNumber: '0000000000000000',
  manufacturer: 'Das Keyboard',
  product: '5Q RGB Mechanical Keyboard',
  release: 2,
  interface: 0,
  usagePage: 11569,
  usage: 11829 }
{ vendorId: 9456,
  productId: 8224,
  path: '/dev/hidraw6',
  serialNumber: '0000000000000000',
  manufacturer: 'Das Keyboard',
  product: '5Q RGB Mechanical Keyboard',
  release: 2,
  interface: 1,
  usagePage: 11569,
  usage: 11829 }
{ vendorId: 9456,
  productId: 8224,
  path: '/dev/hidraw7',
  serialNumber: '0000000000000000',
  manufacturer: 'Das Keyboard',
  product: '5Q RGB Mechanical Keyboard',
  release: 2,
  interface: 2,
  usagePage: 11569,
  usage: 11829 }
```