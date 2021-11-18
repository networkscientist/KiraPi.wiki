# Pigpio daemon
Make sure the pigpio daemon is running by running `sudo pigpiod` in the bash.
# Initialize the DHT22 sensor
```python
dht_init(gpio)
```
Use `dht_init(gpio)` to initialize the dht22 sensor. Log file path and gpio pin have to be set prior to using this function.
## Parameters
* `gpio` The bcm pin number the sensor is attached to.
## Returns
* `dht_sensor` The initialized sensor object.
* `df` The initialized DataFrame. Columns titles are set in the `columns` list.
# Read from a DHT22 sensor
```python
dht_reader(dht_sensor)
```
Use `dht_reader(dht_sensor)` in order to do one dht22 measurement, which will be returned.
## Parameters
* `dht_sensor` The initialized dht22 sensor object.
## Returns
* `data` The measured data with timestamp as a dictionary.
# Do a set of measurements
```python
dht22_multi_measure(dht_sensor, df, ran)
```
Use `dht22_multi_measure` so as to do a set of measurements, all of which will be logged to a CSV file.
## Parameters
* `dht_sensor` The initialized dht22 sensor object
* `df` The DataFrame into which the measurements should be saved. Usually, work with the one created through `dht_init`.
* `ran` The number of measurements to be taken.
## Return
* `df` The passed DataFrame with the newly measured data appended.
# Plot measurements