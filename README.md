# i2c-address-dataset

A curated, **datasheet-checked** dataset of i2c addresses, operating voltages and connector-ecosystem data for 62 of the most common sensors and breakout boards — as plain JSON and CSV, free to use in your own tools, libraries and scanners.

Maintained as the machine-readable companion to **[i2c.net](https://i2c.net)**, the structured reference for the i2c bus.

---

## Why this exists

Every maker eventually hits the same wall: a bus scan prints `0x76` and you have no idea what's answering, two boards fight over `0x68`, or a datasheet quotes `0xEC` when your scanner says `0x76`. The data to resolve all of that is scattered across dozens of datasheets and vendor pages.

This repo collects it in one structured, verified place — **the same dataset that powers the address tables and wiring pages on [i2c.net](https://i2c.net/i2c-addresses/)** — so you can drop it straight into code instead of re-scraping datasheets.

Every address and voltage here was checked against the manufacturer's own datasheet (linked per part), including the clone/variant traps that bite people: the QMC5883L that ships as an "HMC5883L", the PCF8574**A** at `0x38–0x3F`, the BMP280 sold as a BME280.

## What's in the box

| File | What it is |
|------|-----------|
| [`i2c-addresses.json`](i2c-addresses.json) | The full dataset — one record per board, with addresses, voltage range, connector standards, datasheet link |
| [`i2c-address-index.json`](i2c-address-index.json) | Reverse lookup: **address → every part that uses it** (the "what is at `0x68`?" index) |
| [`i2c-addresses.csv`](i2c-addresses.csv) | The same board data as a flat CSV for spreadsheets |
| [`connector-standards.json`](connector-standards.json) | Qwiic, STEMMA QT, Grove, Gravity, Breakout Garden, STEMMA — pinouts, pitch, logic level |

## Schema

Each board record:

```json
{
  "part": "BME280",
  "chip": "Bosch BME280",
  "category": "Environmental",
  "type": "sensor",
  "i2c_addresses": ["0x76", "0x77"],
  "address_selectable": true,
  "voltage_min": 3.3,
  "voltage_max": 5,
  "connector_standards": ["qwiic", "stemma-qt"],
  "datasheet": "https://www.bosch-sensortec.com/products/environmental-sensors/humidity-sensors-bme280/",
  "reference": "https://i2c.net/boards/bme280/"
}
```

Addresses are the **7-bit form** (`0x08`–`0x77`) — what `i2cdetect` and the Arduino `Wire` library use. If a datasheet shows roughly double the number, it's quoting the 8-bit form; shift right one bit. ([Why that happens.](https://i2c.net/i2c-addresses/))

## Use it

**JavaScript / Node**
```js
import data from "./i2c-addresses.json" with { type: "json" };
const at0x68 = data.boards.filter(b => b.i2c_addresses.includes("0x68"));
// -> AMG8833, DS1307, DS3231, MPU-6050, MPU-9250: the classic 0x68 pile-up
```

**Python**
```python
import json
boards = json.load(open("i2c-addresses.json"))["boards"]
selectable = [b["part"] for b in boards if b["address_selectable"]]
```

**Reverse lookup — "what's at this address?"**
```js
import idx from "./i2c-address-index.json" with { type: "json" };
console.log(idx.addresses["0x3C"]);  // ["1.9inch Segment e-Paper", "SH1106 OLED", "SSD1306 OLED"]
```

## Related, on i2c.net

- **[Full i2c address list](https://i2c.net/i2c-addresses/)** — the human-readable version, with reserved ranges and the 7-bit/8-bit explainer
- **[i2c address conflicts](https://i2c.net/i2c-address-conflicts/)** — how to run two devices that share an address
- **[Connector compatibility checker](https://i2c.net/tools/compatibility/)** — which cable/adapter between Qwiic, STEMMA QT, Grove…
- **[i2c bus scanner code](https://i2c.net/blog/i2c-scanner/)** — Arduino, MicroPython and Raspberry Pi

## Contributing

Spotted a wrong address, or a part that belongs here? Open an issue or PR. New entries need a datasheet link so the value can be verified — same bar the rest of the dataset was held to. You can also [submit a board on i2c.net](https://i2c.net/submit-a-board/).

## License & attribution

Released under **[CC BY 4.0](LICENSE)** — free to use, share and adapt, including commercially. The one requirement is attribution: credit **[i2c.net](https://i2c.net)** with a link.

The address and voltage figures are facts drawn from public datasheets; the license covers this curated compilation of them.
