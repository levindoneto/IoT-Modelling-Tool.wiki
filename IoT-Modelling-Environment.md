**Available for admin and normal users.**

### Initial page

![IoT Modelling Environment 1](https://github.com/levindoneto/IoT-Modelling-Tool/blob/master/public/img/wiki/iot-modelling-env-10.png)

### Empty model's restrictions

#### The model, when is empty, cannot be

* Saved.
* Exported.
* Bound.

![IoT Modelling Environment 1](https://github.com/levindoneto/IoT-Modelling-Tool/blob/master/public/img/wiki/iot-modelling-env-2.png)

### Create a digital twin

* The list of details for each device and component is synchronized in real-time with the database.

1.  Drag the components/devices onto the box in the middle.

#### Create connections between components and devices

1.  Drag the subsystem element onto the system element.

![IoT Modelling Environment 1](https://github.com/levindoneto/IoT-Modelling-Tool/blob/master/public/img/wiki/iot-modelling-env-1.png)

### Load a model

1.  Click the button _Load_ on the navigation bar.
    * Only the models which have been added by the logged user appear in the window that pops up.

![IoT Modelling Environment 1](https://github.com/levindoneto/IoT-Modelling-Tool/blob/master/public/img/wiki/iot-modelling-env-6.png)

### Save a created model

1.  Click the button _Save As_ on the navigation bar.

![IoT Modelling Environment 1](https://github.com/levindoneto/IoT-Modelling-Tool/blob/master/public/img/wiki/iot-modelling-env-3.png)

### Save a loaded model

1.  Click the button _Save_ on the navigation bar.

![IoT Modelling Environment 1](https://github.com/levindoneto/IoT-Modelling-Tool/blob/master/public/img/wiki/iot-modelling-env-5.png)

### Delete a model

1.  With the model loaded on the digital twin

![IoT Modelling Environment 1](https://github.com/levindoneto/IoT-Modelling-Tool/blob/master/public/img/wiki/iot-modelling-env-7.png)

2.  Click the button _Clear_.
3.  Click the button _Save_.
4.  Confirm the option by clicking _Yes_.

![IoT Modelling Environment 1](https://github.com/levindoneto/IoT-Modelling-Tool/blob/master/public/img/wiki/iot-modelling-env-8.png)

![IoT Modelling Environment 1](https://github.com/levindoneto/IoT-Modelling-Tool/blob/master/public/img/wiki/iot-modelling-env-9.png)

### Editable Properties

**Type:** `owl:Restriction`.

#### Devices

##### IP

**Format:** `abc.def.ghi.jkl`, being a - l integers from 0 to 10.

##### MAC Address

**Format:** `abcdefghijkl`, being a - l integers from 0 to 10.

* The backend formats the MAC Address to the `ab-cd-ef-gh-ij-kl` format.

#### Components

##### Value (Only for sensors)

**Type:** Number.

### Bind models

#### Requirements

*  Be in the VPN `asa1.informatik.uni-stuttgart.de`. [Cisco AnyConnect Secure Mobility Client](https://www.cisco.com/c/en/us/support/security/anyconnect-secure-mobility-client/tsd-products-support-series-home.html) may be used in the operating system Windows to achieve the connection. 

#### How to bind a model

1.  Create or load a model onto the digital twin.
2.  Click the button _Bind_ from the navigation bar.
3.  The model will be then bound with the [MBP platform](http://192.168.209.176:8080/MBP/).

### Help menu

1.  Click _Help_.
2.  The following image depicts the menu which pops up.

![IoT Modelling Environment 1](https://github.com/levindoneto/IoT-Modelling-Tool/blob/master/public/img/wiki/iot-modelling-env-4.png)