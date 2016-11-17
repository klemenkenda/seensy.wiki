# Configuration

## Streaming Aggregates
Streaming aggregates can be configured in ```server/handlers/config.js```. Tick aggregates represent those that can be updated with only one value (for now only EMA - Exponential Moving Averege), buffer aggregates represent those, that need to be calculated based on all values from a moving window.

Aggregates are built from a matrix, representing relevant time windows (```tickTimes``` and ```buffTimes```) and a list of aggregates (```tickAggregates``` and ```bufAggregates```). From the example below we generate 36 aggregates (6 windows and 6 types of aggregates alltogether). Those aggregates are bound to the stores, keeping sensor measurements for separate sensors and get calculated on-the-fly; as the measurements are coming in.

### Tick Aggregates
```
// config tick aggregates
tickTimes = [
    { name: "1h", interval: 1 },
    { name: "6h", interval: 6 },
    { name: "1d", interval: 24 },
    { name: "1w", interval: 7 * 24 },
    { name: "1m", interval: 30 * 24 },
    { name: "1y", interval: 365 * 24 }
];

tickAggregates = [
    { name: "ema", type: "ema" }
];
```


### Buffer Aggregates
```
// config winbuff aggregates
bufTimes = [
    { name: "1h", interval: 1 },
    { name: "6h", interval: 6 },
    { name: "1d", interval: 24 },
    { name: "1w", interval: 7 * 24 },
    { name: "1m", interval: 30 * 24 },
    { name: "1y", interval: 365 * 24 }
]

bufAggregates = [
    { name: "sum", type: "winBufSum" },
    { name: "min", type: "winBufMin" },
    { name: "max", type: "winBufMax" },
    { name: "var", type: "variance" },
    { name: "ma", type: "ma" }
]
```
