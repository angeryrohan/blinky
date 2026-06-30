# Adding nrf pmic 1300 into any existing project
Documented on: 21/05/26 by Rohan Singh


## Steps:

1. Add an <my_board>.overlay (if does not exist already)

<img width="904" height="586" alt="Screenshot 2026-06-30 at 2 30 57 PM" src="https://github.com/user-attachments/assets/ab3e6376-fe68-4f46-b04a-c8099eaf4ad5" />

2. Do a “Full Pristine Build” (this is required so that when you click on the “Device Tree” option in the nrf connect SDK, it opens the GUI interface for the overlay, and not the SDK File! IMPORTANT)

<img width="363" height="470" alt="Screenshot 2026-06-30 at 2 32 28 PM" src="https://github.com/user-attachments/assets/228481d3-4dd6-453e-b751-773aeb676564" />


3. Click on Device Tree GUI and add your wanted I2C peripheral

<img width="847" height="534" alt="Screenshot 2026-06-30 at 2 32 45 PM" src="https://github.com/user-attachments/assets/9ed4994c-afef-48ea-8210-5eef7777845d" />


4. Add an i2c peripheral by pressing the “+” button on the Device Tree GUI

<img width="601" height="543" alt="Screenshot 2026-06-30 at 2 33 01 PM" src="https://github.com/user-attachments/assets/b9913365-145d-41ea-a02c-cd9cf2cc0504" />

---

5. Select “Enable Peripheral“:

<img width="851" height="505" alt="Screenshot 2026-06-30 at 2 33 18 PM" src="https://github.com/user-attachments/assets/4b132e64-01fb-484d-8372-e68689b8f1c0" />


6. Select from any availabloe i2c peripheral (any):

<img width="849" height="366" alt="Screenshot 2026-06-30 at 2 33 27 PM" src="https://github.com/user-attachments/assets/a250bdf0-b709-46ae-a3f0-fc17a0b38b27" />

---

7. Scroll down in the GUI, you will see your added node here \-> click on “i2c”

<img width="849" height="452" alt="Screenshot 2026-06-30 at 2 34 01 PM" src="https://github.com/user-attachments/assets/9e322079-f201-4e4d-b1cc-30477bc6c76a" />

8. Select your I2C pins here:
<img width="850" height="447" alt="Screenshot 2026-06-30 at 2 34 31 PM" src="https://github.com/user-attachments/assets/30867e64-965c-464b-b10e-068564ad2600" />

---

9. Check for pin conflicts! Make sure your pins aren’ t multiplexed for any other use.

Example, Here:

1. P1.07 is being used as [CTS pin of uart 20 peripheral] AND [SDA pin of i2c21 peripheral]
2. P1.08 is being used as [input pin for button 2 peripheral] AND [SCL pin of i2c21 peripheral]

<img width="569" height="304" alt="Screenshot 2026-06-30 at 2 34 52 PM" src="https://github.com/user-attachments/assets/64fcdad2-f3c8-4e4e-b128-5fce0d32963a" />

10. [If conflicts exist] \-> Resolve them first.

<img width="409" height="380" alt="Screenshot 2026-06-30 at 2 35 56 PM" src="https://github.com/user-attachments/assets/a34b6819-4483-4d77-800a-af750a2dc1ba" />


11. Select the conflicting peripherals (uart 20 in my case, and either change its pin or clear it)

<img width="733" height="447" alt="Screenshot 2026-06-30 at 2 36 17 PM" src="https://github.com/user-attachments/assets/8b4e59cc-d79e-4d11-924a-afeaa3a58b18" />


12. Select the conflicting peripheral (uart 20 in my case, and either change its pin or clear it)

13. In my case, there is 1 more conflict: P1.08, which can be found in the GUI:
    
<img width="844" height="536" alt="Screenshot 2026-06-30 at 2 36 37 PM" src="https://github.com/user-attachments/assets/10456490-fff9-42a6-ace2-d774d9c414be" />

---

14. Now after the pin conflicts cleared! Go into the <your_board>.overlayfile by pressing here:

<img width="848" height="609" alt="Screenshot 2026-06-30 at 2 37 04 PM" src="https://github.com/user-attachments/assets/5449223a-92ae-4158-b96a-3ddf3281b999" />

---

15. Inside your i2c peripheral node (&i2c21 in my case), copy paste this code:



<br><br><br>

`npm1300_ek_pmic: pmic@6b {
compatible = "nordic, npm1300";
reg = <0x6b>;
`
`
npm1300_ek_gpio: gpio-controller {
compatible = "nordic, npm1300-gpio";
gpio-controller;
#gpio-cells = <2>;
ngpios = <5>;
};
`

`
npm1300_ek_regulators: regulators {
compatible = "nordic, npm1300-regulator";
/* limits are set to min/max allowed values */
npm1300_ek_buck 1: BUCK 1 {
regulator-min-microvolt = <1000000>;
regulator-max-microvolt = <3300000>;
};
`

`
npm1300_ek_buck 2: BUCK 2 {
regulator-min-microvolt = <1000000>;
regulator-max-microvolt = <3300000>;
};
`

`
npm1300_ek_ldo 1: LDO 1 {
regulator-min-microvolt = <1000000>;
regulator-max-microvolt = <3300000>;
};
`
`
npm1300_ek_ldo 2: LDO 2 {
regulator-min-microvolt = <1000000>;
regulator-max-microvolt = <3300000>;
};
};
`
`
npm1300_ek_charger: charger {
compatible = "nordic, npm1300-charger";
term-microvolt = <4150000>;
term-warm-microvolt = <4000000>;
current-microamp = <800000>;
dischg-limit-microamp = <1000000>;
vbus-limit-microamp = <800000>;
thermistor-ohms = <10000>;
thermistor-beta = <3380>;
charging-enable;
};
`
`
npm1300_ek_buttons: buttons {
compatible = "gpio-keys";
pmic_button 0: pmic_button_0 {
gpios = < &npm1300_ek_gpio 0 GPIO_ACTIVE_HIGH>;
label = "Pmic button switch 0";
zephyr, code = <INPUT_KEY_0>;
};
};
`

`
npm1300_ek_leds: leds {
compatible = "nordic, npm1300-led";
nordic, led 0-mode = "error";
nordic, led 1-mode = "charging";
nordic, led 2-mode = "host";
};
};
`  
<br><br><br>

<img width="745" height="593" alt="Screenshot 2026-06-30 at 2 39 46 PM" src="https://github.com/user-attachments/assets/3f6dc5e6-7eff-4d15-8be9-076d93132267" />

---

##Knowing when to tweak & why 

<img width="745" height="251" alt="Screenshot 2026-06-30 at 2 39 58 PM" src="https://github.com/user-attachments/assets/e10ac6f4-aa47-42bd-8fb7-4f1ddcb0123f" />

16. Add a node in the device tree: (Set Host interrupt gpio and PMIC interrupt Pin)

<br><br><br>
`
&npm1300_ek_pmic {
host-int-gpios = <&gpio 0 4 0>;
pmic-int-pin = <3>;
};
`

<br><br><br>

> NOTE: they describe both ends of the interrupt line between the PMIC and the So C. If events aren't firing in your app, this is the first place to check against your schematic.

> NOTE: Initial BUCK voltages are decided through resistors in the npm circuitry. (look at npm1300 datasheet), later you could send i2c commands.
<img width="742" height="514" alt="Screenshot 2026-06-30 at 2 41 00 PM" src="https://github.com/user-attachments/assets/2c890c07-ed06-4805-81de-e8674cac9554" />

---

17. Do a pristine Build of the project
18. Possible Error: As shown below \-> Rectify it by changing the i2C peripheral: i2c20/i2c21/i2c22/i2c23

<img width="745" height="512" alt="Screenshot 2026-06-30 at 2 41 20 PM" src="https://github.com/user-attachments/assets/2f2e303e-362a-4895-bbc0-99dbbd113011" />


(specifically for nrf541L5), then pristine building...

---

19. After successful build, now go to the projectfiles: (Time to add fuel guage library + modify main.c to get battery stats!)

20. Build a npm 13xx_fuel_guage sample application from nordic connect SDK.

<img width="741" height="391" alt="Screenshot 2026-06-30 at 2 41 52 PM" src="https://github.com/user-attachments/assets/d6738dfa-f2b5-4d4f-8ae6-c3068aa7c3f2" />
<img width="741" height="314" alt="Screenshot 2026-06-30 at 2 42 03 PM" src="https://github.com/user-attachments/assets/b12c8e19-5b12-4d0c-90d5-6efa3e48b972" />

---

21. Copy & Paste (battery_model_20m Ah.inc, battery_model.inc, fuel_guage.c, fuel_guauge.h) from the /src directory of the fuel guage sample to \-> /src directory of your project.

<img width="369" height="514" alt="Screenshot 2026-06-30 at 2 42 16 PM" src="https://github.com/user-attachments/assets/bfd5c0c3-069a-447a-8b1f-d6e1231512ff" />


22. Copy paste these lines in the CMake Lists.txt present in your project’ s root folder:

<br><br><br>
`
target_sources (app PRIVATE src/fuel_gauge.c)
target_include_directories (app PRIVATE src/fuel_gauge)
`

<br><br><br>
---

23. Copy paste the required headers at the top in main.c : (remove any duplicate headers, already included in your code)

<br><br><br>

`
\#include <zephyr/kernel.h>
\#include <zephyr/device.h>
\#include <zephyr/drivers/gpio.h>
\#include <zephyr/drivers/mfd/npm 13xx.h>
\#include <zephyr/drivers/sensor.h>
\#include <zephyr/sys/printk.h>
\#include "fuel_gauge.h"
`

<br><br><br>

<img width="427" height="184" alt="Screenshot 2026-06-30 at 2 43 08 PM" src="https://github.com/user-attachments/assets/a9039446-2b34-4bab-ba7c-e740539bcd15" />

24. Copy paste these settings into prj.conf of your project (remove the duplicate ones):

![Page 14 image](images/page-014-image-02.png)
<br><br><br>

`
CONFIG_SHELL=y CONFIG_LOG=y CONFIG_LOG_CMDS=y CONFIG_GPIO=y CONFIG_REGULATOR=y CONFIG_SENSOR=y CONFIG_I2C_SHELL=y CONFIG_NRF_FUEL_GAUGE=y CONFIG NRF FUEL GAUGE VARIANT SECONDARY CELL CONFIG_NRF_FUEL_GAUGE_VARIANT_SECONDARY_CELL=y CONFIG_REQUIRES_FLOAT_PRINTF=y CONFIG_MAIN_STACK_SIZE=1536
`
<br><br><br>
<img width="484" height="352" alt="Screenshot 2026-06-30 at 2 43 28 PM" src="https://github.com/user-attachments/assets/8efcff10-a906-4a6f-9249-73fb27cc0511" />

---


25. at the top Below header includes, copy paste this:

<br><br><br>

`
static const struct device *pmic = DEVICE_DT_GET (DT_NODELABEL (npm1300_ek_pmic));
static const struct device *charger = DEVICE_DT_GET (DT_NODELABEL (npm1300_ek_charger));
static volatile bool vbus_connected;
static void event_callback (const struct device *dev, struct gpio_callback *cb, uint 32_t pins)
{
if (pins & BIT (NPM 13XX_EVENT_VBUS_DETECTED)) {
printk("Vbus connected\n");
vbus_connected = true;
}
if (pins & BIT (NPM 13XX_EVENT_VBUS_REMOVED)) {
printk("Vbus removed\n");
vbus_connected = false;
}
}
`
<br><br><br>


26. Paste this inside int main() body at the top (where you’ re initialising):


<br><br><br>

```text
int err_npm;
if (! device_is_ready (pmic)) {
printk("Pmic device not ready.\n");
return 0;
}
if (! device_is_ready (charger)) {
printk("Charger device not ready.\n");
t 0
return 0;
}
if (fuel_gauge_init (charger) < 0) {
printk("Could not initialise fuel gauge.\n");
return 0;
}
static struct gpio_callback event_cb;
gpio_init_callback(&event_cb, event_callback,
BIT (NPM 13XX_EVENT_VBUS_DETECTED) |
BIT (NPM 13XX_EVENT_VBUS_REMOVED));
err_npm = mfd_npm 13xx_add_callback (pmic, &event_cb);
if (err_npm) {
printk("Failed to add pmic callback.\n");
return 0;
}
/* Initialise vbus detection status. */
struct sensor_value val;
int ret_sens = sensor_attr_get (charger, SENSOR_CHAN_CURRENT, SENSOR_ATTR_UPPER_THRESH, &val);
if (ret_sens < 0) {
return false;
}
vbus_connected = (val.val 1 != 0) || (val.val 2 != 0);
printk("PMIC device ok\n");
```
<br><br><br>

27. Call the functionwherever you want to detect the V, I, T, So C, TTE, TTF

fuel_gauge_update (charger, vbus_connected);

28. Build the code.
29. Connect the Li Po Battery’ s [+ve, GND] to [VBAT, GND] pins on the PCB as shown:

---
<img width="360" height="341" alt="Screenshot 2026-06-30 at 2 45 21 PM" src="https://github.com/user-attachments/assets/6c4cb31a-32f7-4947-93ce-04b8a70b5e96" />

30. Flash the code. you will see the output on serial.

<img width="745" height="345" alt="Screenshot 2026-06-30 at 2 45 36 PM" src="https://github.com/user-attachments/assets/c7bc5d26-571f-40af-8af7-1943f88b437e" />

