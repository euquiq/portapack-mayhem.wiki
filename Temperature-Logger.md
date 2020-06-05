# MAX2837 Transceiver
Monitoring MAX2837 temperature is important because **VCO** (Voltage Controlled Oscillator) will maintain lock only while inside +/- 40ºC variation from ambient temperature.

Our Portapack has a temperature logger, available at **DEBUG->Temperature**, thanks to the On-Chip Digital Temperature Sensor, built inside the MAX2837.

MAX2837 Datasheet can be [found here](https://datasheets.maximintegrated.com/en/ds/MAX2837.pdf).

But, on the other hand, the temperature precision on the MAX2837 is too coarse (about +/- 5ºC) to be really useful. This is why jboone, the Portapack creator, finally decided [this value had no real use](https://github.com/sharebrained/portapack-hackrf/issues/8), and thus the temperature widget further development / refinement and usage enhancement was dropped.

## MAX2837 Temperature Sensor

This sensor can be activated and read through the SPI interface. By accessing the **TEMP_SENSE** register we can read the ADC output with a precision of **5 bits**.

* `TA = +25ºC  -> 01111`
* `TA = +85ºC  -> 11101`
* `TA = -40ºC  -> 00001`

The above data is a particularly interesting output reference:  Operating temperature range for MAX2837 goes from -40ºC to +85ºC.

### Temp reading
This is accomplished on `/firmware/application/hw/max2837.cpp` with the following code:

```
reg_t MAX2837::temp_sense() {
	if( !_map.r.rx_top.ts_en ) {
		_map.r.rx_top.ts_en = 1;
		flush_one(Register::RX_TOP);

		chThdSleepMilliseconds(1);
	}

	_map.r.rx_top.ts_adc_trigger = 1;
	flush_one(Register::RX_TOP);

	halPolledDelay(ticks_for_temperature_sense_adc_conversion);

	const auto value = read(Register::TEMP_SENSE);

	_map.r.rx_top.ts_adc_trigger = 0;
	flush_one(Register::RX_TOP);

	return value;
}
```

The above code follows the max2837 datasheet's **Temperature Sensor Readout Through DOUT Pin** procedure, which includes the following steps:

* Enable on-chip temperature sensor by setting address 9 (**RX_TOP**), register 1 (**ts_en**) with value 1.

* Wait a while ( suggested 100us to 1ms, Portapack code waits 1ms) for the sensor to stabilize and settle within 5 to 1 ºC precision.

* Trigger the ADC conversion by setting **RX_TOP** register 0 (**ts_adc_trigger**) with value 1

* According to the max2837 datasheet, the ADC will acquire the temperature value in 2us time (but as we follow the definition of **ticks_for_temperature_sense_adc_conversion** we find a comment in Portapack's code stating a wait of 25 us -shrug-).

* Get the temperature by reading address 7  (**TEMP_SENSE**)

* Finally, turn off the ADC converter by setting address **RX_TOP**, register **ts_adc_trigger** with value 0

## Temperature Logging
The logging code can be found at `/firmware/application/temperature_logger.cpp`.

There is an array **uint8_t samples** dimensioned for 128 temperature values. The sample_interval is set at 5 seconds between each read_sample().

The m0 events dispatcher **handle_rtc_tick** located at `/fimrware/application/event_m0.cpp` taps periodically into the function second_tick(). When the number of seconds defined by **sample_interval** is reached, the temperature is measured and pushed into the **samples** array. 

## Temperature Graph
The temperature graph widget is defined on `/firmware/application/apps/ui_debug.cpp`.

According to our criteria, there are a couple of wrong things with the original Portapack code:

* First, the temperature graph had the y axis going from 0ºC to 60ºC (which is not aligned with MAX2837 data).

* Secondly, when plotting each temperature value, the original sensor value was processed through the following function: `return -45 + sensor_value * 5;`

### Temperature graph fixes

Considering the returned ADC values by MAX2837, specially on the +25ºC returning 01111 (Decimal value 15, as the best "centered" reference value), we reformulated the calculation into:

`return -35 + sensor_value * 4;` 

On the graph side, we changed the Y axis from 0C to 60C into **-40C to 80C** reflecting the real data range sampled from MAX2837. At plotting time, the y coordinate also had to be compensated upwards.


