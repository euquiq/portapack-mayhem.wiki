# MAX2837 Transceiver
Monitoring MAX2837 temperature is important because **VCO** (Voltage Controlled Oscillator) will maintain lock only while inside +/- 40ºC variation from ambient temperature.

Our Portapack has a temperature logger, available at **DEBUG->Temperature**, thanks to the On-Chip Digital Temperature Sensor, built inside the MAX2837.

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

* Wait a while ( suggested 100us to 1ms, Portapack code waits 1ms) for the sensor to stabilize and settle withing 5 to 1 ºC

* Trigger the ADC conversion by setting **RX_TOP** register 0 (**ts_adc_trigger**) with value 1

* According to the max2837 datasheet, the ADC will acquire the temperature value in 2us time.

* Get the temperature by reading address 7  (**TEMP_SENSE**)

* Finally, turn off the ADC converter by setting address **RX_TOP**, register **ts_adc_trigger** with value 0

