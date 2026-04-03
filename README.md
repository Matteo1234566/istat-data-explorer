# istat-data-explorer

Documentation for exploring and interacting with the ISTAT (Italian National Institute of Statistics) SDMX API. The project aims to provide greater transparency, documentation, and accessibility to as many people as possible regarding Italian statistical data available via API.

## Project Structure

```
istat-data-explorer/
├── data/                   # Sample API responses
│   ├── dataflows.json      # Complete list of available datasets
│   ├── holiday_seriesonly.json
│   └── vehicles_seriesonly.json
├── docs/                   # Additional documentation
│   └── datasets_index.json
├── postman/                # Postman collection and environment
│   ├── collection.json
│   └── environment.json
└── prompt/                 # Technical specifications and references
    ├── sdmx-rest_v_*.yaml  # SDMX REST specifications (v1.5, v2.0, v2.2.2)
    └── rest_cheat_sheet.pdf
```

## Quick Start

### Basic Example - Series Keys Only
```bash
curl -s -H "Accept: application/json" \
  "https://esploradati.istat.it/SDMXWS/rest/data/{id}?detail=serieskeysonly"
```

### Main Endpoints

| Endpoint | Description |
|----------|-------------|
| `/dataflow/IT1` | List all available datasets |
| `/dataflow/IT1/{id}` | Get details of a specific dataset |
| `/datastructure/IT1/{dsdId}` | Dataset structure (dimensions, codelist) |
| `/codelist/IT1/{codelistId}` | Allowed codes for a dimension |
| `/data/{dataflowId}?detail=serieskeysonly` | Series keys only (fast) |
| `/data/{dataflowId}?firstNObservations=10` | First N observations (test query) |

## ⚠️ Limitations and Best Practices

> **To prevent overloading the SDMX web service, a limit of 5 queries per minute per IP has been imposed. Exceeding this limit results in an access block lasting between 1 and 2 days.**

- Always use `detail=serieskeysonly` to explore the structure before downloading data
- The ISTAT server responds slowly; some requests may time out
- Responses for entire datasets can be very large (heavy JSON/XML)
- For heavy queries, use dimension filters to reduce the response size
- Using the curl command shown above (`detail=serieskeysonly`) is recommended to avoid timeout issues and excessively large responses

## References

- ISTAT SDMX Web Service: https://esploradati.istat.it/SDMXWS
- Inspired by: https://github.com/ondata/guida-api-istat

## Credits

This project is an independent resource for exploring and interacting with ISTAT APIs.

It is inspired by the work of onData:
https://github.com/ondata/guida-api-istat

All credit for the original initiative goes to their team.

This repository extends and reorganizes publicly available information to improve accessibility and usability.

## License

CC BY-SA 4.0

This project is licensed under the CC BY-SA 4.0 License.
See the LICENSE file for details.
